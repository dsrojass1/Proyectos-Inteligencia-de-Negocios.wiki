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

### Cómo probar la aplicación:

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

Si se desea conservar el modelo por defecto entrenado con los datos base de la Etapa 1, puedes hacer uso del endpoint `POST /reset`.

#### Sección 2. (40%) Desarrollo de la aplicación y justificación:

Los usuarios principales de esta aplicación dentro de la organización serán los directores y tomadores de decisiones en el Fondo de Poblaciones de las Naciones Unidas (UNFPA) y las entidades públicas colaboradoras. Estos usuarios tienen el rol específico de planificar y ejecutar políticas públicas, especialmente en las áreas relacionadas con los Objetivos de Desarrollo Sostenible (ODS) 3 (Salud), 4 (Educación), y 5 (Igualdad de Género). Son responsables de evaluar las necesidades de la población, diseñar programas estratégicos, y tomar decisiones basadas en la información recolectada a través de mecanismos de participación ciudadana.

La aplicación apoyará específicamente el proceso de análisis estratégico de la información textual recopilada de los ciudadanos, automatizando la clasificación de opiniones en categorías correspondientes a los ODS 3, 4 y 5. Este proceso, que tradicionalmente requeriría la intervención manual de expertos, ahora puede realizarse de manera automatizada, mejorando la rapidez con la que se identifican las áreas de preocupación o necesidad. Esto permitirá a los directores y tomadores de decisiones, particularmente los alcaldes de las ciudades, obtener una visión clara y en tiempo real de los problemas sociales más urgentes, priorizando así las acciones y asignación de recursos en función de los resultados. Por lo tanto, la aplicación permite a este rol implementar políticas públicas y asignar recursos a los Objetivos de Desarrollo Sostenible (ODS) que los ciudadanos mencionan con mayor frecuencia como motivo de preocupación.

La integración de esta aplicación en los flujos de trabajo actuales será directa, pues actuará como un complemento a los mecanismos existentes de participación ciudadana, aportando análisis automatizados que se incorporarán a las evaluaciones estratégicas de políticas públicas. Los usuarios podrán utilizar la aplicación para procesar grandes volúmenes de datos textuales de forma rápida y precisa, lo que les permitirá optimizar la toma de decisiones basadas en evidencia. Además, el usuario podrá mejorar la precisión del modelo añadiendo más registros al conjunto de datos de entrenamiento y, según las métricas, decidir si utilizar el modelo actualizado o continuar trabajando con el modelo entrenado con el conjunto básico de datos.

Los beneficios esperados incluyen una mayor eficiencia en el procesamiento de datos y mejor toma de decisiones. La automatización del análisis reducirá el tiempo y los recursos humanos necesarios para procesar las opiniones ciudadanas. Asimismo, la aplicación tendrá la capacidad de mejorar su precisión reentrenando el modelo predictivo para garantizar la calidad y fiabilidad requeridas. Esto es crucial para los directores, quienes dependen de información oportuna y precisa para tomar decisiones estratégicas. La aplicación resuelve el desafío de analizar manualmente grandes volúmenes de datos, lo cual es lento, costoso y propenso a errores. Al implementar esta solución, los directores mejorarán significativamente su capacidad para reaccionar rápidamente ante las preocupaciones ciudadanas, optimizando el diseño de políticas y la distribución de recursos. 

#### Sección 3. (18%) Resultados:

#### Sección 4. (10%) Trabajo en equipo:

| Integrante | Puntos | Rol                                    | Tareas                                                                                          | Horas estimadas | Retos enfrentados                                                       | Formas de resolverlos                                                                                 |
|------------|--------|----------------------------------------|-------------------------------------------------------------------------------------------------|-----------------|--------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| Elkin      | 33     | Líder de proyecto e Ingeniero de datos | Gestión del proyecto, automatización del modelo analítico, aseguramiento de la calidad del proceso | 25 horas        | Coordinación entre integrantes y cumplimiento de plazos ajustados         | Establecer reuniones semanales, seguimiento de tareas en un sistema de gestión de proyectos         |
| Gabriela   | 33     | Ingeniera de software (diseño y resultados) | Diseño de la aplicación, creación de la interfaz de usuario y generación del video de presentación de resultados | 30 horas        | Implementar una interfaz intuitiva que facilite el uso a los tomadores de decisiones | Prototipado inicial, pruebas de usuario, feedback iterativo                                         |
| David      | 33     | Ingeniero de software (desarrollo final)  | Desarrollo del backend de la aplicación, integración con el frontend, actualización del repositorio y la wiki de GitHub, presentación de resultados | 35 horas        | Manejar la integración entre backend y frontend, gestionar la documentación y pruebas finales | Uso de herramientas de control de versiones, pruebas locales exhaustivas, actualización frecuente del repositorio |

Durante el desarrollo del proyecto, la planeación fue clave para garantizar que el equipo avanzara de manera eficiente y organizada. Desde el principio, se definieron roles claros para cada integrante, lo que permitió que cada uno asumiera responsabilidades específicas y pudiera enfocarse en sus tareas. La creación de un cronograma detallado con fechas de entregas y reuniones periódicas nos ayudó a mantener el enfoque en los objetivos y a adaptarnos a cualquier imprevisto que surgiera. Esta estructura organizada facilitó la coordinación y permitió al equipo abordar las diferentes fases del proyecto de manera más fluida, asegurando que el producto final cumpliera con las expectativas.

Sin embargo, como en cualquier proyecto, hubo áreas que podrían mejorar para próximas entregas. Uno de los aspectos que se podría optimizar es la asignación de tiempo para cada tarea. Si bien se establecieron tiempos estimados, en algunos casos las tareas tomaron más tiempo del previsto debido a la complejidad técnica o a la necesidad de ajustes iterativos. En futuras ocasiones, sería útil incorporar un margen adicional en el cronograma para permitir mayor flexibilidad ante cambios o imprevistos. Además, podríamos mejorar la documentación continua del proyecto durante su desarrollo, en lugar de concentrarla al final, lo que facilitaría el trabajo de todos y permitiría una mayor claridad en la fase final.




