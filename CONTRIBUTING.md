# Cómo trabajamos en 2fs Crew

Convenciones comunes para todos los repos de la organización. Si un repo necesita reglas propias, las agrega en su propio `CONTRIBUTING.md`.

## 1. Crear un proyecto nuevo

1. En la organización: **New repository → Repository template: `2fs-crew/template-proyecto`**.
2. Nombre en minúsculas y con guiones: `filtro-fir-fpga`, `bot-telemetria`.
   Prefijos opcionales: `hw-` (hardware), `fw-` (firmware), `sw-` (software), `lab-` (experimentos).
3. Completá el `README.md` y el `CODEOWNERS`.
4. Agregá el proyecto a la tabla del perfil de la org (`.github/profile/README.md`).

## 2. Estructura de cada repo

```
proyecto/
├── README.md        Qué es, cómo se usa, estado y responsables
├── LICENSE
├── .gitignore
├── .gitattributes   Archivos que van por Git LFS
├── docs/            Documentación, informes, diagramas
├── src/             Código fuente (o firmware/, hardware/, según el proyecto)
├── tests/           Pruebas
├── data/            Muestras CHICAS de ejemplo (ver sección 6)
└── .github/
    └── CODEOWNERS   Quién revisa qué
```

Las carpetas se pueden renombrar o agregar según el proyecto, pero mantengan la idea: código, documentación y datos separados.

## 3. Ramas

- `main` siempre funciona. No se pushea directo a `main`.
- Se trabaja en ramas cortas:
  - `feature/descripcion-corta` para funcionalidad nueva
  - `fix/descripcion-corta` para correcciones
  - `docs/descripcion-corta` para documentación
- Cuando está lista, se abre un Pull Request hacia `main`.

## 4. Commits

Seguimos [Conventional Commits](https://www.conventionalcommits.org/es/):

```
feat: agrega filtro FIR pasa-bajos de 64 taps
fix: corrige overflow en la acumulación Q15
docs: documenta el cálculo de coeficientes
refactor: separa la FFT en su propio módulo
test: agrega caso de prueba con señal senoidal
chore: actualiza .gitignore
```

Mensajes en imperativo y en presente. Un commit = un cambio lógico.

## 5. Pull Requests

- Al menos **1 aprobación** de otro integrante antes de mergear.
- Si hay CI, tiene que estar en verde.
- Se mergea con **Squash and merge** para dejar el historial limpio.
- Después del merge se borra la rama.

## 6. Archivos grandes y datos

Lo que entra al historial de git queda para siempre, aunque después se borre.

| Tipo de archivo | Dónde va |
|---|---|
| Código, scripts, proyectos de KiCad | En el repo |
| Muestras chicas de prueba (< 5 MB) | En `data/` |
| Datasets o capturas medianas | Git LFS (configurado en `.gitattributes`) |
| Datasets grandes | Fuera de git (Drive, Zenodo…), con un script o link en el README |
| Binarios generados (firmware compilado, Gerbers, PDFs finales) | En un **Release**, no commiteados |

La cuota de Git LFS es compartida por toda la organización: usarla con criterio.

## 7. Versiones

Cuando algo funciona y vale la pena marcarlo: tag con [SemVer](https://semver.org/lang/es/) (`v0.1.0`, `v1.0.0`) y un Release con notas de qué cambió.

## 8. Issues

- Bugs, tareas e ideas van como Issues, usando las plantillas.
- El tablero de la organización (Projects) junta los issues de todos los repos.
