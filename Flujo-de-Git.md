# Flujo de Git

Cómo trabajamos los tres integrantes en el mismo repositorio sin pisarnos. Todo lo que aparece aquí es el flujo que realmente usamos, con ejemplos del historial del proyecto.

Al momento de escribir esta página, `develop` tiene más de 75 commits y 23 Pull Requests mezclados (hasta el #25), repartidos entre los tres integrantes.

## Reglas

1. **`main`** es solo para entregas. **`develop`** es la rama de integración.
2. Cada cambio se hace en una **rama propia**, creada desde `develop`.
3. **Nadie sube directo a `main` ni a `develop`.** Todo entra por **Pull Request a `develop`**, revisado por otro integrante.
4. Cada integrante modifica solo su carpeta. Si algo del contrato común no sirve, se avisa al grupo antes de cambiarlo.
5. Commits **pequeños y frecuentes**, con prefijo.
6. Antes de empezar a trabajar, siempre: `git pull origin develop`.

## Ramas

| Tipo | Nombre | Ejemplos reales |
|---|---|---|
| Entrega | `main` | |
| Integración | `develop` | |
| Funcionalidad nueva | `feature/...` | `feature/motor-valoracion`, `feature/moneda-usd`, `feature/interfaz-base`, `feature/dashboard`, `feature/formularios`, `feature/desglose-y-precio`, `feature/concordancia-excel`, `feature/readme-y-capital` |
| Corrección | `fix/...` | `fix/portafolio-mock` |
| Documentación | `docs/...` | `docs/readme-wiki` |

El nombre dice en una frase qué se está haciendo, en minúsculas y con guiones.

## Prefijos de commit

| Prefijo | Cuándo se usa | Ejemplo real |
|---|---|---|
| `feat:` | Algo nuevo que funciona | `feat: agrega TablaDatos con estilo oscuro` |
| `fix:` | Corrige un error | `fix: completa serie_valor y proximos_flujos en PortafolioMock` |
| `refactor:` | Reorganiza el código sin cambiar lo que hace | `refactor: rediseña el menú lateral` |
| `docs:` | Documentación | `docs: agrega el manual de uso` |
| `test:` | Pruebas | |

Un commit por idea: si un cambio toca tres archivos con tres propósitos distintos, son tres commits.

## El ciclo de trabajo, paso a paso

**1. Partir de `develop` actualizada y crear la rama:**

```powershell
git checkout develop
git pull origin develop
git checkout -b feature/mi-cambio
```

**2. Trabajar y hacer commits.** Se agrega cada archivo por separado (en VS Code, con el botón `+` del panel Source Control) y se escribe el mensaje con prefijo:

```powershell
git add interfaz/vista_activos.py
git commit -m "feat: agrega VistaActivos con formulario dinámico"
```

Conviene agregar los archivos por nombre y no con `git add .`, para no subir por accidente archivos de prueba o del entorno.

**3. Subir la rama:**

```powershell
git push -u origin feature/mi-cambio
```

(`-u` solo hace falta la primera vez; después basta con `git push`.)

**4. Abrir el Pull Request en GitHub:**

- Pulsar **Compare & pull request**.
- **Revisar que la base sea `develop`** (GitHub suele proponer `main`).
- Título con prefijo y una descripción corta de qué incluye.
- Elegir como revisor a otro integrante.

**5. Revisión y merge.** Quien revisa mira la pestaña **Files changed** y aprueba o pide cambios. Si piden cambios, se hacen en la misma rama (commit y push) y el Pull Request se actualiza solo. Quien autoriza hace el **Merge**.

**6. Actualizar `develop` en el computador:**

```powershell
git checkout develop
git pull origin develop
```

## Mantener la rama al día

Si `develop` avanzó mientras trabajabas, trae lo nuevo a tu rama **antes de abrir el Pull Request**:

```powershell
git pull origin develop
```

Si trae cambios, Git crea un commit de *merge* y abre un editor con el mensaje. Se guarda (`Ctrl+S`) y se cierra esa pestaña. Para que ese editor sea VS Code y no una terminal con vim, se configura una vez:

```powershell
git config --global core.editor "code --wait"
```

Conviene hacer primero los commits propios y luego el `pull`, para no mezclar cambios sin confirmar.

## Conflictos

Un conflicto ocurre cuando dos ramas cambiaron las mismas líneas de un archivo y Git no sabe cuál conservar. **Ejemplo real:** el Pull Request #17 (el Dashboard) mostró el aviso *"This branch has conflicts that must be resolved"* en el archivo `interfaz/tema.py`.

Cómo se resuelve, en el computador:

1. Traer `develop` a la rama: `git pull origin develop`. Git dice `CONFLICT` y nombra el archivo.
2. Abrir el archivo. Los bloques en conflicto están marcados así:

   ```text
   <<<<<<< HEAD
   (la versión de tu rama)
   =======
   (la versión de develop)
   >>>>>>> origin/develop
   ```

3. Decidir qué se conserva. VS Code ofrece los botones **Accept Current Change**, **Accept Incoming Change** y **Accept Both Changes**. Se lee cada bloque antes de elegir.
4. Buscar con `Ctrl+F` que no quede ningún `<<<<<<<`, `=======` ni `>>>>>>>`.
5. Guardar, ejecutar el programa para comprobar que sigue funcionando, marcar el archivo con `+` y hacer el commit.
6. `git push`. El Pull Request se actualiza solo y el aviso desaparece.

Si algo se complica a mitad de camino, `git merge --abort` vuelve al punto de partida sin perder nada.

## Errores que tuvimos y cómo se resolvieron

| Qué pasó | Qué hacer |
|---|---|
| El Pull Request se abrió contra `main` en vez de `develop` (salían 23 commits y 21 archivos que no eran míos) | En la página del Pull Request, pulsar el lápiz junto al título y cambiar la base a `develop` con **Change base** |
| Al hacer commit, VS Code dice *"There are no staged changes to commit"* | Cancelar, marcar cada archivo con el botón `+` y volver a hacer commit. No elegir *Always*, porque agregaría también archivos que no se quieren subir |
| `fatal: a branch named '...' already exists` | La rama ya existe: usar `git checkout nombre-de-la-rama` (sin `-b`) |
| Una vista falla con `ModuleNotFoundError` después de cambiar de rama | Esa rama no tiene los archivos de la otra. Traerlos con `git merge nombre-de-la-otra-rama` |
| Al descargar un archivo queda como `tema (1).py` | Borrar el viejo y renombrar el nuevo con el nombre exacto, para no duplicar |
| Se ve la carpeta `.venv` en Source Control | No hacer commit: el `.gitignore` debe ignorarla. Avisar a quien administra el repositorio |

## Comandos que más usamos

| Comando | Para qué sirve |
|---|---|
| `git status` | Ver qué archivos cambiaron y cuáles están preparados |
| `git branch` | Ver las ramas locales y en cuál estás |
| `git checkout rama` | Cambiarse de rama |
| `git checkout -b rama` | Crear una rama nueva y cambiarse a ella |
| `git pull origin develop` | Traer lo último de `develop` |
| `git add archivo` | Preparar un archivo para el commit |
| `git commit -m "feat: ..."` | Guardar los cambios preparados |
| `git push` | Subir los commits a GitHub |
| `git log --oneline --graph -10` | Ver los últimos commits y cómo se unen las ramas |
| `git merge --abort` | Cancelar un merge con conflictos |
