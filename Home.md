# Proyectos Inteligencia de Negocios
## Proyecto 1
### Etapa 1
- [NoteBook ejecutado](https://github.com/dsrojass1/Proyectos-Inteligencia-de-Negocios/blob/main/Proyecto%201/Etapa%201/proyecto_1.ipynb)
- [Documento](https://github.com/dsrojass1/Proyectos-Inteligencia-de-Negocios/blob/main/Proyecto%201/Etapa%201/Documento.pdf)
- [Modelo](https://github.com/dsrojass1/Proyectos-Inteligencia-de-Negocios/blob/main/Proyecto%201/Etapa%201/pipeline_logistic_reg.pkl)
- [Predicciones](https://github.com/dsrojass1/Proyectos-Inteligencia-de-Negocios/blob/main/Proyecto%201/Etapa%201/predictions.xlsx)
- [Video](https://www.canva.com/design/DAGP0fhP7cU/osuxj94jf71DtNZBSooIEA/view?utm_content=DAGP0fhP7cU&utm_campaign=designshare&utm_medium=link&utm_source=recording_view) 

---

### Etapa 2

#### Sección 1 (20%) Proceso de automatización del proceso de preparación de datos, construcción del modelo, persistencia del modelo y acceso por medio de API:

Utilizando el pipeline del [modelo](https://github.com/dsrojass1/Proyectos-Inteligencia-de-Negocios/blob/main/Proyecto%201/Etapa%201/pipeline_logistic_reg.pkl) desarrollado en la Etapa 1, se implementó un servicio API REST basado en el framework FastAPI. FastAPI fue seleccionado debido a su velocidad, simplicidad y capacidad para crear APIs de alto rendimiento. Además, facilita la validación de datos mediante Pydantic, la creación de documentación automática para los endpoints, y su compatibilidad con la mayoría de los entornos de despliegue y herramientas modernas de desarrollo.

La estructura de la aplicación incluye los siguientes archivos clave: 
- **`main.py`**: contiene la lógica principal de la API, con los endpoints `/predict` y `/retrain`.
- **`pipeline_logistic_reg.pkl`**: el modelo entrenado en la Etapa 1, guardado como un archivo pickle para su uso en predicciones.
- **`generate_json_test.py`**: script que convierte el archivo de datos `ODScat_345.xlsx` en un archivo JSON para probar el endpoint `/retrain`.
- **`requirements.txt`**: lista de dependencias necesarias para ejecutar la aplicación (incluyendo FastAPI, scikit-learn, dill, entre otras).
- **`ODScat_345.xlsx`**: archivo de datos utilizado para reentrenar el modelo mediante el endpoint `/retrain`.
- **`test.txt`**: archivo JSON generado para realizar pruebas con el endpoint de reentrenamiento.

### Cómo probar la aplicación (Back-end):

1. **Crear un entorno virtual en Python**:
   Para aislar las dependencias de la aplicación, es recomendable crear un entorno virtual en la consola. Para ello, sigue estos pasos:
   
   - Navega a la carpeta del proyecto (`Proyecto 1/Etapa 2/app`).
   - Crea un entorno virtual usando el siguiente comando:
     ```bash
     python -m venv .venv
     ```
   - Activa el entorno virtual:
     - En Windows:
       ```bash
       .venv\Scripts\activate
       ```
     - En macOS/Linux:
       ```bash
       source .venv/bin/activate
       ```

2. **Instalar las dependencias**:
   Con el entorno virtual activado, instala las dependencias necesarias ejecutando:
   ```bash
   pip install -r requirements.txt
   ```

3. **Ejecutar el servidor de FastAPI**:
   Una vez instaladas las dependencias, puedes iniciar el servidor de FastAPI con el siguiente comando:
   ```bash
   uvicorn main:app --reload
   ```
   Esto lanzará la aplicación en modo de desarrollo y permitirá el acceso a la API.

4. **Acceder a la documentación de la API**:
   Una vez que el servidor esté en funcionamiento, puedes acceder a la documentación automática que genera FastAPI en la siguiente URL:
   ```
   http://127.0.0.1:8000/docs
   ```
   Aquí verás la documentación de los endpoints disponibles (`/predict` y `/retrain`), con la opción de probarlos directamente desde el navegador.

5. **Probar el endpoint `/predict`**:
   - En la documentación de la API, selecciona el endpoint `/predict`.
   - Realiza una petición POST con un cuerpo de datos en el siguiente formato:
     ```json
     {
       "Textos_espanol": [
         "Los hospitales están llenos y los médicos no tienen buenas condiciones de trabajo",
         "Las universidades no tienen fondos y los estudiantes desertan antes de terminar su pregrado",
         "Las niñas no tienen las mismas libertades y derechos que los niños durante el colegio"
       ]
     }
     ```
   - Al enviar la solicitud, recibirás las predicciones del modelo en formato JSON, con las categorías SDG correspondientes a cada texto.

6. **Probar el endpoint `/retrain`**:
   - Para probar el endpoint `/retrain`, primero necesitas generar un archivo JSON de prueba usando el script `generate_json_test.py`. Esto se hace ejecutando:
     ```bash
     python generate_json_test.py
     ```
     Este comando generará un archivo `test.txt` con el formato adecuado para el reentrenamiento.
   - Luego, desde la documentación de la API, selecciona el endpoint `/retrain` y sube el contenido del archivo `test.txt` en el cuerpo de la solicitud:
     ```json
     {
       "Textos_espanol": ["texto1", "texto2", ...],
       "sdg": [1, 2, ...]
     }
     ```
   - Al realizar la petición, el modelo se reentrenará con los nuevos datos y los datos base de forma conjunta, y recibirás las métricas de evaluación (precisión, recall, y F1-score) en la respuesta.

> Definiciones de reentrenamiento 

1. **Reentrenamiento únicamente con los nuevos datos provistos por el usuario**
**En este enfoque, el modelo se reentrena únicamente utilizando los nuevos datos que el usuario proporciona como input, sin incorporar los datos históricos o base de la etapa 1. El modelo se ajusta por completo a las nuevas muestras, generando un modelo actualizado basado en información más reciente.**

**Ventaja**: Permite una adaptación rápida a cambios en el contexto o en los datos que el modelo debe procesar, lo cual es útil en situaciones donde los patrones subyacentes de los datos cambian con frecuencia.

**Desventaja**: El riesgo de sobreajuste o "overfitting" es alto, ya que el modelo puede adaptarse demasiado a los nuevos datos y perder generalización. También, al no incluir los datos históricos, el modelo podría desaprender patrones útiles que estaban presentes en el conjunto de datos anterior.

**2. Reentrenamiento con los nuevos datos y los datos base de la etapa 1 de forma conjunta (sin discriminar entre entrenamiento y validación)**
**En este enfoque, el modelo se entrena nuevamente utilizando tanto los nuevos datos proporcionados por el usuario como los datos base de la etapa 1. Todos los datos se tratan de manera conjunta como un único conjunto de entrenamiento, sin separar explícitamente los nuevos datos para fines específicos de entrenamiento o validación.**

**Ventaja**: Este método garantiza que el modelo tenga en cuenta tanto la nueva información como los patrones históricos, lo que puede resultar en un modelo más equilibrado y robusto. Además, es más sencillo y menos propenso a generar sobreajuste que el primer enfoque.

**Desventaja**: Existe la posibilidad de que los datos más antiguos dominen los nuevos, diluyendo el impacto de los patrones recientes que podrían ser cruciales para mejorar la predicción en el contexto actual.

3. **Reentrenamiento con los nuevos datos y los datos base de la etapa 1 de forma conjunta, pero diferenciando el uso de los nuevos datos**
**En este enfoque, el modelo se reentrena utilizando los datos históricos de la etapa 1 y los nuevos datos provistos por el usuario, pero el usuario puede especificar si los nuevos datos se deben utilizar como parte del conjunto de entrenamiento o como parte del conjunto de validación. Esto permite una mayor flexibilidad para analizar el impacto de los nuevos datos en el rendimiento del modelo.**

Ventaja: Ofrece un mayor control sobre cómo se utilizan los nuevos datos en el proceso de entrenamiento, lo que permite experimentar con diferentes configuraciones para maximizar el rendimiento del modelo. Además, es útil para evaluar cómo los nuevos datos afectan la capacidad predictiva del modelo.

Desventaja: Es un proceso más complejo y requiere que el usuario tenga un conocimiento más profundo del impacto que los nuevos datos pueden tener en el modelo. También puede ser difícil de implementar si no se tiene una clara distinción entre datos de entrenamiento y validación.

> **Definición adoptada en el proyecto:** En el proyecto se implementó la segunda definición de reentrenamiento, donde el modelo se reentrena utilizando tanto los nuevos datos proporcionados por el usuario como los datos base de la etapa 1 de forma conjunta, sin discriminar los nuevos datos para fines de entrenamiento o validación. Esta decisión se tomó porque, en el contexto del negocio, es crucial mantener el conocimiento histórico del modelo sobre patrones previos, ya que los ODS (Objetivos de Desarrollo Sostenible) son lineamientos que no cambian abruptamente en el tiempo, y es importante que el modelo tenga en cuenta tanto la información más reciente como la acumulada. Además, este enfoque equilibra la robustez y la simplicidad del proceso de reentrenamiento, lo que es ventajoso para los tomadores de decisiones que desean mantener un modelo actualizado sin complicaciones adicionales.

Si se desea conservar el modelo por defecto entrenado con los datos base de la Etapa 1, puedes hacer uso del endpoint `POST /reset`.

### Cómo probar la aplicación (Front-end):

#### 1. Requisitos previos

Antes de ejecutar la aplicación, asegúrate de tener instalados los siguientes componentes:

- Node.js (versión 14.x o superior)
- npm (versión 6.x o superior)

Puedes verificar si ya los tienes instalados con los siguientes comandos:

```bash
node -v

npm -v
```
#### 2. Instalación

Instala las dependencias necesarias para ejecutar la aplicación:

```bash
npm install
```

Además, instala las siguientes librerías adicionales:

```bash
npm install react-bootstrap bootstrap
npm install react-router-dom --save
npm install papaparse
npm install axios
npm install react-plotly.js plotly.js
npm install react-chartjs-2 chart.js
```

Una vez instaladas todas las dependencias, puedes ejecutar la aplicación en modo de desarrollo con el siguiente comando:

```bash
npm start
```

Esto abrirá automáticamente una ventana en tu navegador con la aplicación ejecutándose en `http://localhost:3000`.

#### Sección 2. (40%) Desarrollo de la aplicación y justificación:

Los usuarios principales de esta aplicación dentro de la organización serán los directores y tomadores de decisiones, específicamente, los secretarios de planeación de los municipios nacionales en asociación con la UNFPA. Estos usuarios tienen el rol específico de planificar y ejecutar políticas públicas, especialmente en las áreas relacionadas con los Objetivos de Desarrollo Sostenible (ODS) 3 (Salud), 4 (Educación), y 5 (Igualdad de Género). Son responsables de evaluar las necesidades de la población, diseñar programas estratégicos, y tomar decisiones basadas en la información recolectada a través de mecanismos de participación ciudadana.

La aplicación apoyará específicamente el proceso de análisis estratégico de la información textual recopilada de los ciudadanos, automatizando la clasificación de opiniones en categorías correspondientes a los ODS 3, 4 y 5. Este proceso, que tradicionalmente requeriría la intervención manual de expertos, ahora puede realizarse de manera automatizada, mejorando la rapidez con la que se identifican las áreas de preocupación o necesidad. Esto permitirá a los directores y tomadores de decisiones, obtener una visión clara y en tiempo real de los problemas sociales más urgentes, priorizando así las acciones y asignación de recursos en función de los resultados. Por lo tanto, la aplicación permite a este rol implementar políticas públicas y asignar recursos a los Objetivos de Desarrollo Sostenible (ODS) que los ciudadanos mencionan con mayor frecuencia como motivo de preocupación.

La integración de esta aplicación en los flujos de trabajo actuales será directa, pues actuará como un complemento a los mecanismos existentes de participación ciudadana, aportando análisis automatizados que se incorporarán a las evaluaciones estratégicas de políticas públicas. Los usuarios podrán utilizar la aplicación para procesar grandes volúmenes de datos textuales de forma rápida y precisa, lo que les permitirá optimizar la toma de decisiones basadas en evidencia. Además, el usuario podrá mejorar la precisión del modelo añadiendo más registros al conjunto de datos de entrenamiento y, según las métricas, decidir si utilizar el modelo actualizado o continuar trabajando con el modelo entrenado con el conjunto básico de datos.

Los beneficios esperados incluyen una mayor eficiencia en el procesamiento de datos y mejor toma de decisiones. La automatización del análisis reducirá el tiempo y los recursos humanos necesarios para procesar las opiniones ciudadanas. Asimismo, la aplicación tendrá la capacidad de mejorar su precisión reentrenando el modelo predictivo para garantizar la calidad y fiabilidad requeridas. Esto es crucial para los directores, quienes dependen de información oportuna y precisa para tomar decisiones estratégicas. La aplicación resuelve el desafío de analizar manualmente grandes volúmenes de datos, lo cual es lento, costoso y propenso a errores. Al implementar esta solución, los directores mejorarán significativamente su capacidad para reaccionar rápidamente ante las preocupaciones ciudadanas, optimizando el diseño de políticas y la distribución de recursos. 

#### Sección 3. (18%) Resultados:

[Video] (https://www.canva.com/design/DAGTIyPIing/bStamNkIwYkf9qgeCTdE3g/watch?utm_content=DAGTIyPIing&utm_campaign=designshare&utm_medium=link&utm_source=editor)

#### Sección 4. (10%) Trabajo en equipo:

| Integrante | Puntos | Rol                                    | Tareas                                                                                          | Horas estimadas | Retos enfrentados                                                       | Formas de resolverlos                                                                                 |
|------------|--------|----------------------------------------|-------------------------------------------------------------------------------------------------|-----------------|--------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| Elkin      | 33     | Líder de proyecto e Ingeniero de datos | Gestión del proyecto, automatización del modelo analítico, aseguramiento de la calidad del proceso | 25 horas        | Coordinación entre integrantes y cumplimiento de plazos ajustados         | Establecer reuniones semanales, seguimiento de tareas en un sistema de gestión de proyectos         |
| Gabriela   | 33     | Ingeniera de software (diseño y resultados) | Diseño de la aplicación, creación de la interfaz de usuario y generación del video de presentación de resultados | 30 horas        | Implementar una interfaz intuitiva que facilite el uso a los tomadores de decisiones | Prototipado inicial, pruebas de usuario, feedback iterativo                                         |
| David      | 33     | Ingeniero de software (desarrollo final)  | Desarrollo del backend de la aplicación, integración con el frontend, actualización del repositorio y la wiki de GitHub, presentación de resultados | 35 horas        | Manejar la integración entre backend y frontend, gestionar la documentación y pruebas finales | Uso de herramientas de control de versiones, pruebas locales exhaustivas, actualización frecuente del repositorio |

Durante el desarrollo del proyecto, la planeación fue clave para garantizar que el equipo avanzara de manera eficiente y organizada. Desde el principio, se definieron roles claros para cada integrante, lo que permitió que cada uno asumiera responsabilidades específicas y pudiera enfocarse en sus tareas. La creación de un cronograma detallado con fechas de entregas y reuniones periódicas nos ayudó a mantener el enfoque en los objetivos y a adaptarnos a cualquier imprevisto que surgiera. Esta estructura organizada facilitó la coordinación y permitió al equipo abordar las diferentes fases del proyecto de manera más fluida, asegurando que el producto final cumpliera con las expectativas.

Sin embargo, como en cualquier proyecto, hubo áreas que podrían mejorar para próximas entregas. Uno de los aspectos que se podría optimizar es la asignación de tiempo para cada tarea. Si bien se establecieron tiempos estimados, en algunos casos las tareas tomaron más tiempo del previsto debido a la complejidad técnica o a la necesidad de ajustes iterativos. En futuras ocasiones, sería útil incorporar un margen adicional en el cronograma para permitir mayor flexibilidad ante cambios o imprevistos. Además, podríamos mejorar la documentación continua del proyecto durante su desarrollo, en lugar de concentrarla al final, lo que facilitaría el trabajo de todos y permitiría una mayor claridad en la fase final.




