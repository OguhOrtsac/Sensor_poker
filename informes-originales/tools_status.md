# Estado de herramientas — Laboratorio APK Unity (análisis estático)

Fecha de verificación: 2026-11-29 (VM Linux, Ubuntu 24.04.5 LTS, root, Python 3.12.3).
Directorio de trabajo: `~/workspace/apk_lab/` (`tools/`, `apk_raw/`, `unpacked/`, `output/`).
Disco: 148 GB libres tras la instalación. Herramientas instaladas: ~1,7 GB en total.

> Nota importante: al inicio de esta sesión `apk_raw/`, `unpacked/` y `output/` estaban
> vacíos. Durante la sesión apareció en `apk_raw/` un archivo `PokerX_v1.0.0030.apk`
> y contenido descomprimido en `unpacked/` y `output/analysis/`. **Yo no lo descargué
> ni lo generé** (mi tarea prohibía descargar APKs) y **no lo analicé**. Fue otro
> proceso/agente concurrente. Este informe cubre solo la preparación y verificación
> de herramientas.

## 1. Java (OpenJDK) — FUNCIONA

Se instalaron **dos** JDK con apt, porque Ghidra 12.2 exige JDK 25:

| JDK | Versión verificada | Ruta | Comando |
|-----|-------------------|------|---------|
| OpenJDK 21 | `21.0.13.1` (2026-11-17) | `/usr/lib/jvm/java-21-openjdk-amd64` | `java -version` / `javac -version` |
| OpenJDK 25 | `25.0.5.1` (2026-11-17) | `/usr/lib/jvm/java-25-openjdk-amd64` | `/usr/lib/jvm/java-25-openjdk-amd64/bin/java -version` |

- Instalación: `apt-get install -y openjdk-21-jdk` y luego
  `apt-get install -y openjdk-25-jdk-headless` (ambas con salida EXIT:0).
- El `java` por defecto del sistema es ahora **25.0.5.1** (update-alternatives cambió
  al instalar JDK 25). JADX se verificó funcionando tanto con JDK 21 como con JDK 25.
- Para Ghidra, usar `JAVA_HOME=/usr/lib/jvm/java-25-openjdk-amd64`.

## 2. JADX — FUNCIONA (v1.5.7)

- **Ruta:** `~/workspace/apk_lab/tools/jadx/` — binario: `bin/jadx` (CLI) y `bin/jadx-gui`
- **Descarga:** https://github.com/skylot/jadx/releases/download/v1.5.7/jadx-1.5.7.zip
  (72 MB). Última release estable según redirect `releases/latest` → tag `v1.5.7`
  (2026-11-18).
- **Verificación:**
  - `unzip -t -q jadx-1.5.7.zip` → `No errors detected in compressed data` (OK).
  - `./bin/jadx --version` → `1.5.7` (EXIT:0), con JDK 21 y también con JDK 25.
  - `./bin/jadx --help` → muestra uso completo (dex/apk/jar/class/smali, etc.).
  - **Prueba funcional:** se compiló un `Hello.java` de prueba, se empaquetó en
    `hello.jar` y `jadx -d out hello.jar` descompiló correctamente:
    `sources/defpackage/Hello.java` contiene `System.out.println("hola-lab");`.
- **SHA256 calculado:** `1755e4242ade71a077438723689f404079592ec7764a3a0572f98fef94ebcbf3`
- **Advertencia de hash:** un listado de terceros (Uptodown/ExeAtlas) publica
  `996bf3e9…1612bd5` para este archivo, que **no coincide** con el hash calculado.
  La página oficial de GitHub no publica SHA256 para este asset, así que ese hash
  de terceros no es autoritativo. La integridad del ZIP (`unzip -t`) y la prueba
  funcional pasaron, por lo que JADX se da por verificado por funcionamiento,
  no por ese hash. Si se quiere certeza total, re-descargar y comparar de nuevo
  antes del análisis real.

## 3. Ghidra — FUNCIONA (12.2)

- **Ruta:** `~/workspace/apk_lab/tools/ghidra/ghidra_12.2_PUBLIC/`
- **Descarga:** https://github.com/NationalSecurityAgency/ghidra/releases/download/Ghidra_12.2_build/ghidra_12.2_PUBLIC_20261016.zip
  (544 MB / 569.712.708 bytes). Tag `Ghidra_12.2_build`, publicado 2026-10-22.
- **SHA256 calculado:** `2c2cd776db3c1f6a097ba418922378ac3649cadd5e844a6f5f088ae628a7be67`
  — **coincide exactamente** con el SHA256 publicado en las notas de la release.
- **Versión confirmada:** `Ghidra/application.properties` → `application.version=12.2`.
- **Verificación:**
  - `support/analyzeHeadless --help` (con `JAVA_HOME` = JDK 25) → imprime el uso
    completo de Headless Analyzer, EXIT:0. Sin GUI, como se pedía.
  - **Prueba funcional:** `analyzeHeadless /tmp/ghidra_smoke_proj SmokeProj -import /bin/true -noanalysis`
    → `REPORT: Import succeeded`, EXIT:0; creó `SmokeProj.gpr` y `SmokeProj.rep`.
- **Requisito clave:** Ghidra 12.2 exige **JDK 25 de 64 bits o superior** (JDK 21
  no basta). Por eso se instaló OpenJDK 25. Usar siempre JDK 25 para Ghidra.

## 4. Il2CppDumper — FUNCIONA CON LIMITACIÓN (v6.7.46)

- **Ruta:** `~/workspace/apk_lab/tools/il2cppdumper/` — `Il2CppDumper.dll` (+ `.exe`,
  `config.json`, scripts `ghidra.py`, `ida.py`, etc.)
- **Descarga:** https://github.com/Perfare/Il2CppDumper/releases/download/v6.7.46/Il2CppDumper-net6-v6.7.46.zip
  (397 KB). Última release `v6.7.46` (2024-07-06). El repositorio lleva ~2 años
  sin commits; es la última versión disponible.
- **SHA256 calculado:** `db9bbbc538e33abfb057c7757ae5d6c1f16a05fdc0d13af8a5a67ea31faaba0c`
  (sin hash publicado para comparar).
- **Runtime .NET:** `Il2CppDumper.runtimeconfig.json` exige `Microsoft.NETCore.App 6.0.0`
  (`tfm: net6.0`). En apt de Ubuntu 24.04 **no existe** `dotnet-runtime-6.0`
  (solo 8.0 y 10.0). Se instaló `dotnet-runtime-8.0`:
  `Microsoft.NETCore.App 8.0.34` en `/usr/lib/dotnet` (`dotnet --list-runtimes` OK;
  `dotnet --version` falla porque solo hay runtime, no SDK — esperado).
- **Verificación:**
  - Sin roll-forward: `dotnet Il2CppDumper.dll` → error EXIT:150,
    `You must install or update .NET… Framework: 'Microsoft.NETCore.App', version '6.0.0'`.
  - **Con `DOTNET_ROLL_FORWARD=LatestMajor`:** `dotnet Il2CppDumper.dll` (sin args)
    → `usage: Il2CppDumper <executable-file> <global-metadata> <output-directory>`,
    EXIT:0. **Verificado que arranca y responde.**
  - Con archivos inexistentes como argumentos también imprime el uso y sale 0;
    el comportamiento real de volcado **no está verificado aún**: hace falta un
    `libil2cpp.so` + `global-metadata.dat` reales.
- **Uso correcto en esta VM:**
  `DOTNET_ROLL_FORWARD=LatestMajor dotnet ~/workspace/apk_lab/tools/il2cppdumper/Il2CppDumper.dll <libil2cpp.so> <global-metadata.dat> <salida>`
- **Limitaciones:**
  - El publicador documenta soporte Unity 5.3–2022.2; la compatibilidad con
    Unity más nuevo no está establecida.
  - Alternativa si el roll-forward falla con un APK concreto: instalar .NET 6
    desde Microsoft (no está en apt) o probar un port en Python (no instalado;
    no se encontró una alternativa Python madura y verificada en esta sesión).

## 5. Herramientas auxiliares — FUNCIONAN

| Herramienta | Versión | Ruta | Verificación |
|-------------|---------|------|--------------|
| apktool | `2.7.0-dirty` | `/usr/bin/apktool` | `apktool --version` → `2.7.0-dirty` (apt) |
| aapt (v1) | `v0.2-debian` | `/usr/bin/aapt` | `aapt version` → `Android Asset Packaging Tool, v0.2-debian` (apt) |
| androguard | `4.1.4` | `~/workspace/apk_lab/tools/venv-androguard/bin/androguard` | `androguard --help` OK (ver nota) |
| unzip | `6.00` | `/usr/bin/unzip` | preinstalado, verificado |
| file | `5.45` | `/usr/bin/file` | preinstalado, verificado |
| strings (binutils) | `2.42` | `/usr/bin/strings` | preinstalado, verificado |
| Python | `3.12.3` | `/usr/bin/python3` | preinstalado |
| git / curl / wget | — | `/usr/bin/git`, `/usr/bin/curl`, `/usr/bin/wget` | preinstalados |

- **androguard — nota:** la instalación con pip del sistema **falló**:
  `ERROR: Cannot uninstall typing_extensions 4.10.0, RECORD file not found.
  Hint: The package was installed by debian.` y `ModuleNotFoundError: No module named 'androguard'`.
  Solución aplicada: entorno virtual Python en `~/workspace/apk_lab/tools/venv-androguard`
  (`python3 -m venv`), `pip install androguard` dentro del venv → **4.1.4**,
  `androguard --help` funciona. Usar siempre el binario del venv, no el pip del sistema.
- **aapt2 — NO instalado:** `aapt2` no está como paquete standalone en apt de
  Ubuntu 24.04; viene con Android SDK build-tools. `aapt` (v1) sí está y sirve
  para `dump badging` / `dump xmltree` básicos. Si el flujo exige `aapt2`
  (p. ej. para `AndroidManifest.xml` binario), habrá que instalar Android SDK
  build-tools o usar `apktool d` / androguard en su lugar.

## 6. Incidencias durante la preparación

- **GitHub API con rate-limit:** `api.github.com` devolvió
  `API rate limit exceeded` sin autenticación. Solución: resolver la última
  release con el redirect de `https://github.com/<repo>/releases/latest`,
  extraer los nombres de asset del HTML de la release y confirmar
  nombres/hashes con búsqueda web. Todas las descargas se hicieron directas
  desde `github.com` por HTTPS.
- **JADX / hash de terceros:** ver sección 2 (hash de Uptodown no coincide;
  no es hash oficial).
- **.NET 6 no disponible en apt:** ver sección 4 (resuelto con .NET 8 +
  `DOTNET_ROLL_FORWARD=LatestMajor`).
- **pip del sistema bloqueado para androguard:** ver sección 5 (resuelto con venv).

## 7. Resumen rápido

| Herramienta | Estado |
|-------------|--------|
| OpenJDK 21 | ✅ Funciona (21.0.13.1) |
| OpenJDK 25 | ✅ Funciona (25.0.5.1) — **obligatorio para Ghidra 12.2** |
| JADX 1.5.7 | ✅ Funciona (descompilación probada en jar de prueba) |
| Ghidra 12.2 | ✅ Funciona (SHA256 verificado; `analyzeHeadless --help` e importación headless probadas) |
| Il2CppDumper 6.7.46 | ⚠️ Funciona con `DOTNET_ROLL_FORWARD=LatestMajor` (.NET 8); volcado real aún sin probar (falta APK) |
| apktool 2.7.0 | ✅ Funciona |
| aapt v1 | ✅ Funciona (aapt2 no instalado) |
| androguard 4.1.4 | ✅ Funciona (solo en venv `tools/venv-androguard`) |
| unzip / file / strings / Python 3.12 | ✅ Preinstalados y verificados |

**No se descargó ningún APK, no se accedió a Google Drive y no se instaló ningún APK
en esta sesión.** El entorno está listo para recibir el APK y empezar el flujo de
análisis estático.
