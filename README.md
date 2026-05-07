# 🚀 Taller básico de Git y GitHub

Bienvenido al repositorio del taller. Aquí vas a encontrar los archivos que usamos durante la clase.

---

## 📋 Requisitos previos

Antes de clonar este repositorio necesitás tener instalado:

- **Git for Windows** → https://git-scm.com/download/win
- **Visual Studio Code** → https://code.visualstudio.com/

Para verificar que Git quedó instalado correctamente, abrí **Git Bash** y ejecutá:

```bash
git --version
```

Si ves algo como `git version 2.x.x`, estás listo.

---

## 💻 ¿Qué es Git Bash?

Git Bash es una terminal que viene incluida con Git for Windows. Te permite ejecutar comandos de Git y navegar por tus carpetas.

Para abrirla: click derecho en el escritorio o en cualquier carpeta → **"Open Git Bash here"**

---

## 🗂️ Navegación básica antes de clonar

Antes de clonar, necesitás saber moverte por tus carpetas desde la terminal. Estos son los tres comandos que vas a usar:

| Comando | ¿Qué hace? |
|---|---|
| `pwd` | Muestra en qué carpeta estás ahora mismo |
| `ls` | Lista los archivos y carpetas que hay |
| `cd nombre` | Entra a una carpeta |
| `cd ..` | Sube un nivel (sale de la carpeta actual) |

---

## 📥 Cómo clonar este repositorio

Seguí estos pasos en orden desde **Git Bash**:

### Paso 1 — Abrí Git Bash

Abrí Git Bash. Por defecto vas a estar en tu carpeta de usuario. Verificalo con:

```bash
pwd
```

Vas a ver algo como `/c/Users/TuNombre`

---

### Paso 2 — Navegá a donde querés guardar el proyecto

Primero mirá qué carpetas tenés disponibles:

```bash
ls
```

Entrá a la carpeta donde quieras guardar el proyecto. Por ejemplo, si tenés una carpeta `Documentos`:

```bash
cd Documentos
```

Verificá que entraste correctamente:

```bash
pwd
```

> 💡 **Tip:** podés presionar `Tab` para autocompletar el nombre de una carpeta mientras escribís.

---

### Paso 3 — Clona el repositorio

Con este comando vas a descargar todos los archivos del taller en tu computadora:

```bash
git clone https://github.com/MarceloDetlefsen/taller_git.git
```

Git va a crear automáticamente una carpeta llamada `taller_git` con todo adentro.

---

### Paso 4 — Entrá a la carpeta del proyecto

```bash
cd taller_git
```

Confirmá que estás adentro y que los archivos están ahí:

```bash
pwd
ls
```

Deberías ver los archivos del taller listados.

---

### Paso 5 — Abrí el proyecto en VS Code

```bash
code .
```

El punto `.` le dice a VS Code que abra la carpeta en la que estás.

---

## ✅ Resumen de comandos

```bash
# 1. Ver dónde estás
pwd

# 2. Ver qué hay en la carpeta
ls

# 3. Moverte a Documentos (o donde quieras)
cd Documentos

# 4. Clonar el repo
git clone https://github.com/MarceloDetlefsen/taller_git.git

# 5. Entrar a la carpeta
cd taller_git

# 6. Ver los archivos
ls

# 7. Abrir en VS Code
code .
```

---

## ❓ Problemas comunes

**`git: command not found`**
→ Git no está instalado o no se reinició la terminal después de instalarlo. Cerrá y volvé a abrir Git Bash.

**`cd: Documentos: No such file or directory`**
→ El nombre de la carpeta puede estar en inglés. Probá con `cd Documents`.

**`code .` no abre VS Code**
→ Durante la instalación de VS Code hay que marcar la opción *"Add to PATH"*. Reinstalalo marcando esa opción.

---

Cualquier duda con el uso de Git y GiHub me puedne escribir 🙋