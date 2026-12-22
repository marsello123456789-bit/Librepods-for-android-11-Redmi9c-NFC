# Инструкция для AI: LibrePods для Android 11 (Redmi 9C NFC)

## 1. Исходный проект

- Upstream: `https://github.com/librepods-org/librepods`
- Базовая версия: тег/релиз **v1.0.4** (FOSS-сборка).
- Android-проект находится в каталоге `android/`.
- Пакет: `me.kavishdevar.librepods`.
- Нужный флейвор: `foss` (minSdk 30). Флейвор `play` не использовать — у него minSdk 36.
- Зафиксируйте версию v1.0.4: адреса патчей `libbluetooth.so` привязаны к прошивке телефона, а не к версии upstream.

```bash
git clone https://github.com/librepods-org/librepods.git
cd librepods
git checkout v1.0.4
```

## 2. Инструменты

| Инструмент | Назначение |
|---|---|
| Git | Клонирование upstream и фиксация версии |
| JDK 21 | Обязателен: в проекте `sourceCompatibility`/`targetCompatibility = JavaVersion.VERSION_21` |
| Android SDK | `compileSdk = 37`, `targetSdk = 37`, `platform-tools` (adb), `build-tools` |
| Android NDK 27.0.12077973 | Требуется проектом (`ndkVersion`), ABI-фильтр `armeabi-v7a` |
| CMake 3.22.1 | Требуется проектом (`externalNativeBuild.cmake.version`) |
| Gradle Wrapper 9.4.1 | Уже в репозитории: `android/gradlew` (Linux/macOS) или `android/gradlew.bat` (Windows). Отдельно Gradle ставить не нужно |
| Python 3 | Вспомогательные скрипты `patch-lib.py` и `make-module.py` (не входят в upstream) |
| adb | Установка APK, сбор логов, проверка устройства |
| Magisk | Установка модуля с патченым `libbluetooth.so` |
| ARM/Thumb-дизассемблер | `llvm-objdump`, `objdump`, radare2 или Ghidra — для проверки и поиска смещений в `libbluetooth.so` |
| apktool / aapt2 / dexdump | Только для инспекции готового APK, **не** для редактирования Kotlin-исходников |

Переменные окружения:

- `JAVA_HOME` → каталог JDK 21
- `ANDROID_HOME` и `ANDROID_SDK_ROOT` → каталог Android SDK
- `PATH` → добавить `%ANDROID_HOME%/platform-tools` (или `$ANDROID_HOME/platform-tools`)
- при необходимости создать `android/local.properties` с `sdk.dir=<путь к Android SDK>`

## 3. Последовательность работы и отладки

### Этап 1. Сбор информации об устройстве

```bash
adb shell getprop ro.product.model
adb shell getprop ro.miui.ui.version.code
adb shell getprop ro.build.version.sdk
adb shell getprop ro.product.cpu.abi
```

Для Redmi 9C NFC (M2006C3MNG): Android 11 (SDK 30), MIUI V125 (12.5), `armeabi-v7a`.

Сохраните исходную библиотеку Bluetooth:

```bash
adb shell su -c "cp /system/lib/libbluetooth.so /sdcard/libbluetooth.orig.so"
adb pull /sdcard/libbluetooth.orig.so
```

Проверьте SHA-256 исходника:

```
bfb7db8fcb6313f78a4db173eb15cda9427612ad9e9147cccd88bf353649391c
```

Если хеш/размер/байты отличаются — **не применяйте патчи v4 вслепую**: адреса и машинный код специфичны для конкретной сборки `libbluetooth.so`. Найдите нужные функции в дизассемблере и повторите анализ.

### Этап 2. Патчи native-библиотеки (v4)

Файл: `libbluetooth.so`, ELF 32-bit ARM, код Thumb-2. Для этой сборки виртуальный адрес связан с файловым смещением как:

```
file_offset = vaddr - 0x1000
```

Патчи (P1–P5):

| # | vaddr | file offset | Было | Стало | Назначение |
|---|---|---|---|---|---|
| P1 | `0x245d2e` | `0x244d2e` | `94f8e100` | `012000bf` | `l2c_fcr_chk_chan_modes`: принудительно `allowed_modes = BASIC (1)` |
| P2 | `0x256acc` | `0x255acc` | `2088` | `4c20` | `SDP_SetLocalDiRecord`: DID VendorID = `0x004C` (Apple) |
| P3 | `0x256b44` | `0x255b44` | `6088` | `0120` | DID VendorIDSource = `0x0001` (Bluetooth SIG) |
| P4 | `0x245dd2` | `0x244dd2` | `94f8e100` | `012000bf` | `l2c_fcr_adj_our_req_options`: принудительный BASIC-ветка (`mode=0`) |
| P5 | `0x245dfa` | `0x244dfa` | `94f8e100` | `012000bf` | Inline-проверка внутри `adj_our_req_options`: `allowed_modes = BASIC` |

Принцип работы `patch-lib.py`:

- читает исходный `libbluetooth.so`;
- для каждого патча проверяет, что байты по смещению **точно совпадают** с ожидаемыми (`assert`), и только потом заменяет;
- записывает результат в `bt-patch/system/lib/libbluetooth.so`;
- печатает SHA-256 и список изменённых диапазонов.

Ожидаемый SHA-256 патченой библиотеки:

```
8bc29d8045cff0b3abb23a9d7e9ae3e9941f686234251cef61c1d3306ea1fd55
```

Важно: это хеш **`libbluetooth.so`**, а не ZIP-архива модуля. Хеш ZIP будет другим.

В `bt-patch/` могут лежать промежуточные архивы v2/v3 — они нерабочие (в v3 были ошибочные 2-байтовые перезаписи `BL` и неверная ветка, затем откатены). Использовать только **v4**.

### Этап 3. Сборка Magisk-модуля

Структура архива (файлы лежат в корне ZIP):

```
librepods-bt-l2cap-v4.zip
├── META-INF/com/google/android/update-binary
├── META-INF/com/google/android/updater-script
├── customize.sh
├── module.prop
└── system/lib/libbluetooth.so
```

`module.prop` для v4:

```properties
id=librepods-bt-vendorid
name=LibrePods Bluetooth VendorID + L2CAP BASIC patch
version=v1.0.4-patched-4
versionCode=4
author=LibrePods port (local build)
description=Patches system libbluetooth.so: Apple VendorID (0x004C) in SDP DID, and forces ertm_info.allowed_modes=L2CAP_FCR_CHAN_OPT_BASIC in l2c_fcr_chk_chan_modes and l2c_fcr_adj_our_req_options so MTK stack accepts BASIC L2CAP configuration and does not disconnect AACP channels.
```

`customize.sh`:

```sh
#!/system/bin/sh
SKIPMOUNT=false
PROPFILE=false
POSTFSDATA=false
LATESTARTSERVICE=false
ui_print "- Installing LibrePods Bluetooth patch (libbluetooth.so)"
set_perm_recursive $MODPATH 0 0 0755 0644
```

Сборка ZIP (Python 3, без сжатия исходников вручную):

```python
import zipfile
with zipfile.ZipFile("librepods-bt-l2cap-v4.zip", "w", zipfile.ZIP_DEFLATED) as z:
    z.write("module/module.prop", "module.prop")
    z.write("module/customize.sh", "customize.sh")
    z.write("module/META-INF/com/google/android/update-binary",
            "META-INF/com/google/android/update-binary")
    z.write("module/META-INF/com/google/android/updater-script",
            "META-INF/com/google/android/updater-script")
    z.write("system/lib/libbluetooth.so", "system/lib/libbluetooth.so")
```

После сборки достаньте `system/lib/libbluetooth.so` из ZIP и проверьте его SHA-256 — он должен быть `8bc29d80...`.

### Этап 4. Исправление приложения (исходники, не apktool)

Файл: `android/app/src/main/java/me/kavishdevar/librepods/services/AirPodsService.kt`, метод `connectToSocket(adapter, device, manual)`.

Что исправлено:

1. AACP-сокет (PSM 4097) создаётся и подключается с таймаутом 5 с. **Сразу после `socket.connect()`** выполняется регистрация:
   ```kotlin
   BluetoothConnectionManager.aacpSocket = socket
   BluetoothConnectionManager.attSocket = null
   ```
2. ATT-сокет (PSM 31) вынесен в отдельную корутину и больше не блокирует AACP:
   ```kotlin
   CoroutineScope(Dispatchers.IO).launch {
       val xposedRemotePref = XposedRemotePrefProvider.create()
       if (xposedRemotePref.getBoolean("vendor_id_hook", false)) {
           var attSocket: BluetoothSocket? = null
           try {
               val newAttSocket = createBluetoothSocket(
                   adapter, device,
                   ParcelUuid.fromString("00000000-0000-0000-0000-000000000000"),
                   31
               )
               attSocket = newAttSocket
               withTimeout(3000.milliseconds) { newAttSocket.connect() }
               BluetoothConnectionManager.attSocket = newAttSocket
               attManager.startReader()
               attManager.readCharacteristic(ATTHandles.LOUD_SOUND_REDUCTION)
               attManager.readCharacteristic(ATTHandles.TRANSPARENCY)
               attManager.readCharacteristic(ATTHandles.HEARING_AID)
           } catch (e: Exception) {
               Log.w(TAG, "ATT socket unavailable, continuing with AACP only: ${e.message}")
               try { attSocket?.close() } catch (_: Exception) {}
               if (BluetoothConnectionManager.attSocket === attSocket) {
                   BluetoothConnectionManager.attSocket = null
               }
           }
       }
   }
   ```
3. Только после этого отправляются AACP handshake, feature flags, notification request и запрос ключей.

Причина: если ATT (PSM 31) отклоняется с `L2CAP reason=0x0004`, исключение ранее прерывало весь `connectToSocket()` и AACP handshake не проходил. Теперь ATT изолирован: ошибка логируется как warning, поток продолжается.

### Этап 5. Русская локализация

- Исходные строки: `android/app/src/main/res/values/strings.xml`.
- Добавить `android/app/src/main/res/values-ru/strings.xml` и перевести все строки (200+ ключей).
- Ключевые строки: `hearing_aid` → «Слуховой аппарат» (не «Слухоблуд»), `conversation_boost` → «Контактный буст», `ambient_noise_reduction` → «Подавление окружающего шума».
- Проверить, что набор ключей в `values-ru/strings.xml` совпадает с `values/strings.xml` (скриптом сравнить множества имён).

### Этап 6. Сборка APK

Из каталога `android/`:

```bash
# Linux/macOS
./gradlew assembleFossDebug --stacktrace --console=plain

# Windows
gradlew.bat assembleFossDebug --stacktrace --console=plain
```

Перед запуском должны быть заданы `JAVA_HOME` (JDK 21) и `ANDROID_HOME` / `ANDROID_SDK_ROOT`.

Результат: `android/app/build/outputs/apk/foss/debug/app-foss-debug.apk` (debug-подпись, отдельные `zipalign`/`apksigner` не требуются).

Если сборка ругается на версии SDK/NDK/CMake — установить через SDK Manager именно `platforms;android-37`, `ndk;27.0.12077973`, `cmake;3.22.1`.

### Этап 7. Установка и тестирование на устройстве

1. Скопировать `librepods-bt-l2cap-v4.zip` на телефон.
2. Magisk Manager → Modules → Install Module → выбрать ZIP → перезагрузить телефон.
3. Проверить применённый патч:
   ```bash
   adb shell su -c "sha256sum /system/lib/libbluetooth.so"
   ```
   Ожидается `8bc29d80...` (для 64-битных устройств путь будет `/system/lib64/...`, но здесь архитектура 32-битная).
4. Установить APK:
   ```bash
   adb install -r app-foss-debug.apk
   ```
5. **Не выполнять** `adb shell pm clear me.kavishdevar.librepods` — это удалит настройки и сохранённое состояние.
6. Выдать приложению разрешения, подключить AirPods Pro 2 через Настройки → Bluetooth, открыть приложение.
7. Снять лог:
   ```bash
   adb logcat -c
   adb shell am force-stop me.kavishdevar.librepods
   adb shell monkey -p me.kavishdevar.librepods -c android.intent.category.LAUNCHER 1
   # подождать 30–35 секунд
   adb logcat -b all -d -v time > test_logcat.txt
   ```

Что должно быть в логе:

- `AACPManager: Sending packet: 04 00 04 00 09 00 28 02 00 00 00` — handshake уходит;
- `AACPManager: Control command: 28 - 02` — команда обрабатывается;
- отсутствует `l2c_csm_w4_l2cap_connect_rsp: L2CAP connection rejected ... reason=0x0004`;
- отсутствует `disconnect_chnl` для AACP;
- отсутствует `SOCK_LIST: free(id = 5) - NO app_fd!`;
- при отказе ATT есть warning «ATT socket unavailable, continuing with AACP only», но подключение продолжается;
- A2DP остаётся рабочим после перезапуска приложения.

### Этап 8. Включение hearing-aid

1. В приложении открыть раздел «Слуховой аппарат».
2. Включить переключатель и настроить параметры (усиление, tone, Conversation Boost, Ambient Noise Reduction).
3. Команды hearing-aid отправляются через AACP (4-байтовый формат payload, совместимый с WPods).
4. Проверить в логах отправку control-команд и отсутствие разрыва AACP-сокета. Если параметры не применяются — подождать 10–15 с и повторить, проверить, что AACP-соединение живо.

## 4. Адаптация под другое устройство

1. Сравнить `ro.product.cpu.abi`: для 32-бит библиотека `/system/lib/libbluetooth.so`, для 64-бит — `/system/lib64/libbluetooth.so`.
2. Сравнить SHA-256 исходной библиотеки с `bfb7db8f...`. Если не совпадает:
   - найти в дизассемблере `l2c_fcr_chk_chan_modes`, `l2c_fcr_adj_our_req_options`, `SDP_SetLocalDiRecord`;
   - определить новые vaddr и файловые смещения;
   - проверить ожидаемые байты и пересобрать патч детерминированно.
3. Другая версия Android/MIUI может менять поведение Bluetooth-стека (SDP, L2CAP FCR, ATT) — тестировать заново по логам.
4. Пользователю без инструментов сборки выдавать готовые APK и ZIP; ему достаточно инструкции по установке.

## 5. Частые ошибки и что помнить

| Ошибка | Как правильно |
|---|---|
| Патчить `libbluetooth.so` без проверки байтов / вслепую | Сверять SHA-256 исходника и assert ожидаемых байтов по каждому смещению (v3 с 2-байтовыми `BL` был нерабочим) |
| Подключать ATT синхронно | ATT (PSM 31) — в отдельной корутине с timeout и try/catch; ошибка не должна прерывать AACP |
| Править Kotlin через apktool | Редактировать исходники и собирать Gradle (`assembleFossDebug`); apktool — только для инспекции |
| Считать хеш ZIP хешем библиотеки | Проверять `system/lib/libbluetooth.so` внутри ZIP / на устройстве |
| Забыть локализацию | Переводить все ключи `values-ru/strings.xml` и сверять их с `values/strings.xml` |
| Делать `pm clear` | Не очищать данные приложения — потеряются настройки |
| Использовать `play`-флейвор | Для Android 11 только `foss` (minSdk 30) |

## 6. Что сохранять неизменным, а что адаптировать

**Сохранять неизменным:**

- смысл и последовательность 5 патчей v4 (BASIC-режим FCR + Apple VendorID/VendorIDSource);
- изоляцию ATT в `connectToSocket()`;
- структуру Magisk-модуля и `module.prop`;
- русские строки локализации;
- сборку через `assembleFossDebug`, пакет `me.kavishdevar.librepods`.

**Адаптировать:**

- смещения/байты патчей под конкретную сборку `libbluetooth.so`;
- путь к библиотеке (`/system/lib` vs `/system/lib64`) для другой архитектуры;
- тексты интерфейса и дополнительные переводы;
- параметры hearing-aid под конкретную прошивку AirPods.
