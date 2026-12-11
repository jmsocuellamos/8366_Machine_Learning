# Machine Learning para Clasificación

**Curso 2026–2027 · Universidad Miguel Hernández de Elche**

Web del curso: **https://jmsocuellamos.github.io/8366_Machine_Learning/**

Este repositorio contiene la web y los materiales de la asignatura *Machine Learning para Clasificación*.

## Sobre el curso

> *Aquí no estudias machine learning. Trabajas en Core Analytics.*

La materia se organiza como **Core Analytics**, una consultora de ciencia de datos ficticia en la que los estudiantes son los equipos de analistas. Se aprende desarrollando, analizando y criticando **estudios de caso**: hay un cliente, unos datos y una decisión que depende de lo que el equipo haga con ellos.

El diseño reproduce a propósito las competencias que el mercado laboral pide hoy a un científico o ingeniero de datos, y que un examen convencional no llega a medir. Todos los cuadernos se ejecutan en Google Colab desde el navegador, sin instalar nada.

## Contenidos del curso

| Bloque | Nivel | Contenido |
|---|---|---|
| **01 · Fundamentos de matemáticas y aprendizaje automático** | Básico | Álgebra lineal, cálculo y geometría. Introducción al aprendizaje automático. |
| **02 · Introducción a Scikit-Learn** | Básico | Lectura de datos, limpieza, *feature engineering* y normalización. Bases de datos de trabajo. |
| **03 · Aprendizaje no supervisado** | Intermedio | Reducción de la dimensión y *clustering*. |
| **04 · Aprendizaje supervisado inicial** | Intermedio | Modelos básicos para tareas de clasificación, árboles de decisión y *bagging*. |
| **05 · Aprendizaje supervisado avanzado** | Avanzado | Random Forest, *boosting* (GB, AdaBoost, XGBoost, LightGBM), Isolation Forest y SHAP. |
| **06 · Complementos** | Avanzado | Ética e IA responsable. Despliegue de modelos con Streamlit, Gradio y Dash. |
| **07 · Laboratorio de aprendizaje no supervisado** | Avanzado | Casos prácticos de aprendizaje no supervisado. |
| **08 · Laboratorio de aprendizaje supervisado** | Avanzado | Casos prácticos de aprendizaje supervisado. |
| **09 · Proyectos de asesoría** | Avanzado | Encargos de clientes con datos reales: dosier de proyectos y bancos de datos. |

En total hay **48 cuadernos de Colab**: 31 de teoría y 17 de laboratorio. Además hay **30 presentaciones en PDF** y los documentos de evaluación.

## Competencias adquiridas

Además del machine learning, la materia entrena y evalúa dos competencias profesionales:

- **Equipos, no individuos.** Los proyectos reales de machine learning se desarrollan en equipo. Por eso se trabaja negociando decisiones, asumiendo roles, gestionando un repositorio compartido y cumpliendo plazos.
- **Comunicar es la mitad del trabajo.** Se trata de convertir un resultado en una decisión que alguien pueda tomar. Se practica con un artículo, un informe ejecutivo y una defensa oral en contexto empresarial.

## Evaluación

La materia sigue un modelo de **evaluación continua** basado en estudios de caso:

- Cada grupo resuelve **cuatro estudios de caso** completos: dos de aprendizaje no supervisado y dos de supervisado.
- Cada caso se comunica en formatos profesionales: artículo de investigación, informe técnico ejecutivo y presentación oral.
- La **evaluación oral** es el componente principal, porque comprueba que cada estudiante domina el pipeline completo.

Los detalles están en la carpeta `documentos/`: sistema y criterios, características de las pruebas, rúbricas, guías y plantillas. Los formularios de registro de grupos, la bitácora y la evaluación por pares se enlazan desde la web.

## Apartados de la web

1. **Sobre este curso**.
2. **Competencias adquiridas**.
3. **Materiales del curso**: los nueve bloques, con buscador y filtros.
4. **Sistema de evaluación**: normativa, guías y plantillas, y formularios de evaluación.
5. **Profesorado del curso**.
6. **Preguntas frecuentes**.

## Estructura del repositorio

```
├── index.html         Web del curso (GitHub Pages)
├── cuadernos/         Cuadernos de Google Colab (.ipynb)
│   ├── bloque-01 … bloque-06
│   └── laboratorios/
│       ├── no-supervisado/
│       └── supervisado/
├── presentaciones/    Presentaciones en PDF de cada tema (bloque-01 … bloque-06)
├── documentos/        Sistema de evaluación, guías (PDF) y plantillas (Word)
└── .nojekyll          Indica a GitHub Pages que publique los ficheros tal cual
```

Los **bancos de datos** de los proyectos no están en este repositorio. Se cargan desde [ia4legos/MachineLearning](https://github.com/ia4legos/MachineLearning/tree/main/datacore), así los cuadernos funcionan sin cambiar sus rutas de carga.

## Cómo usar los cuadernos

1. En la web, pulsa el enlace del cuaderno que quieras. Se abre en Colab directamente desde este repositorio.
2. Colab lo carga en modo de solo lectura. Para guardar tus cambios usa **Archivo → Guardar una copia en Drive** y trabaja siempre sobre tu copia.

## Cómo actualizar un material

Sustituye el fichero en su carpeta **manteniendo el mismo nombre**. La web y el enlace de Colab seguirán funcionando sin tocar `index.html`.

Para añadir un material nuevo, súbelo a su carpeta y añade su enlace en el bloque correspondiente de `index.html`.

## Profesorado

**Javier Morales**. Departamento de Estadística, Matemáticas e Informática, Universidad Miguel Hernández de Elche. Área de Estadística e Investigación Operativa.
[ORCID 0000-0002-7814-5176](https://orcid.org/0000-0002-7814-5176)

Material desarrollado por los equipos de trabajo de [IA4LEGOS](https://ia4legos.umh.es/).

## Licencia

El código de este repositorio se distribuye bajo la licencia [GNU GPL v3](LICENSE). Los cuadernos indican en su cabecera la licencia de su contenido.
