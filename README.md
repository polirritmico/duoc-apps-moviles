# AprendiendoTurco

## Español

### Sobre el proyecto

Proyecto de la asignatura Desarrollo de Aplicaciones Móviles (DSY1105), Duoc UC.

Integrantes: Rodrigo Callealta y Eduardo Bray.

Es un juego para personas que hablan turco y quieren aprender español. Aunque la carpeta del proyecto se llama AprendiendoTurco, la aplicación enseña español desde el turco. El contexto y las explicaciones están en turco y las alternativas en español. Las primeras pantallas tienen algunas etiquetas en ambos idiomas.

### Contexto, problemática y objetivos

El proyecto plantea una problemática simulada: una persona turcohablante que comienza a aprender español necesita practicar conversaciones cotidianas y comprender cuándo una expresión resulta cercana, formal, inadecuada o confusa. Conocer la traducción literal no siempre basta para elegir una respuesta apropiada en una situación familiar o para entender expresiones chilenas.

El público objetivo son personas que hablan turco y tienen un nivel inicial de español. La solución es una historia interactiva breve, con instrucciones y explicaciones en turco, diálogos y alternativas en español, y oportunidades de reintentar sin perder la escena.

El objetivo general es apoyar la práctica de comprensión de español en situaciones cotidianas mediante decisiones dentro de una conversación. Los objetivos específicos son:

- Practicar saludos, conversaciones sobre el desayuno, solicitudes de café, colaboración familiar y despedidas.
- Diferenciar respuestas cercanas y formales de respuestas inadecuadas para el contexto.
- Comprender vocabulario y expresiones chilenas mediante explicaciones en turco.
- Entregar retroalimentación visual, sonora y háptica, y una recompensa visual al completar la historia.

El alcance actual es una historia de cinco preguntas. Es una actividad de práctica y no un curso completo ni una evaluación certificada del nivel de español.

### Historia y funcionamiento

El jugador es Juan, está casado con Ana y tiene tres hijos. La familia acaba de mudarse y Juan trabaja doble turno. Antes de salir al trabajo, debe completar una conversación con su familia.

La historia tiene cinco preguntas con cuatro alternativas cada una:

1. Saludar al despertar.
2. Contar cómo durmió y proponer desayunar.
3. Pedir un café.
4. Ayudar a despertar a los niños.
5. Despedirse para ir al trabajo.

En cada pregunta hay:

- Una respuesta válida cercana o cariñosa.
- Una respuesta válida más formal.
- Una respuesta ruda en ese contexto que permite aprender una expresión chilena.
- Una respuesta incorrecta por confusión de vocabulario o de situación.

Las dos respuestas válidas permiten avanzar. La elección cambia el contexto de la siguiente pregunta; se pueden combinar respuestas cercanas y formales durante la misma partida. Las respuestas inadecuadas muestran su explicación y permiten reintentar.

### Qué incluye

- Inicio de sesión con dos cuentas de prueba y mensajes de error.
- Pantallas de bienvenida, contexto, preguntas y final.
- Traducciones al turco y explicaciones para las veinte alternativas.
- Animación de la explicación con AnimatedVisibility, desvanecimiento, escala con rebote y desplazamiento vertical; indicador de progreso animado.
- Cuatro sonidos según el tipo de respuesta y una marimba al entrar a la pantalla final.
- Vibración breve al seleccionar una respuesta correcta, si el dispositivo dispone de vibrador.
- Una fotografía de un perrito como recompensa al completar la historia, obtenida desde Dog CEO, con el vocabulario «Perro — Köpek».
- Botón para volver al inicio y comenzar otra partida.

Está hecha en Kotlin con Jetpack Compose y Material 3. Usa modelos y ViewModels para separar los datos, la lógica y las pantallas. El estado se maneja con StateFlow, la navegación con Navigation Compose y los sonidos con SoundPool.

### Tecnologías y arquitectura

La configuración está en [app/build.gradle.kts](app/build.gradle.kts), [gradle/libs.versions.toml](gradle/libs.versions.toml) y los archivos de Gradle:

- Kotlin, Jetpack Compose y Material 3 para la aplicación y la interfaz.
- ViewModel, StateFlow y Navigation Compose para la lógica, el estado y la navegación.
- Retrofit 2.11.0, Gson y corrutinas para la API; Coil 3.3.0 para cargar la imagen.
- Android Gradle Plugin 9.3.3 y Gradle Wrapper 9.5.0.
- SDK de compilación y destino 37, SDK mínimo 24 y versión de la app 1.0.
- JDK 25 para el proceso de Gradle; compatibilidad del código Java configurada en Java 11.
- JUnit 4, MockK, kotlinx-coroutines-test y MockWebServer para pruebas locales; Compose UI Test y AndroidX Test para pruebas en dispositivo.

La organización sigue una separación por responsabilidades: las pantallas presentan el estado y envían acciones a los ViewModels; estos mantienen la lógica y consultan los repositorios. `QuizRepository` accede a `DemoQuizDataSource`, con las preguntas locales. `DogRepository` consulta `DogApiService`, valida la respuesta y entrega la URL de la imagen.

El flujo de navegación es: **inicio de sesión → bienvenida → contexto → preguntas → final con recompensa → bienvenida**. La lógica permite avanzar solo con una respuesta válida; los reintentos mantienen la escena y el camino anterior. El estado de la partida vive en memoria.

### Animaciones de la interfaz

Las animaciones están implementadas con Jetpack Compose en [PreguntaScreen.kt](app/src/main/java/cl/duoc/aprendiendoturco/ui/screens/PreguntaScreen.kt). Su propósito es destacar la retroalimentación después de elegir una alternativa y mostrar el progreso de la actividad.

- **Aparición de la explicación:** `AnimatedVisibility` muestra el bloque de retroalimentación cuando `estado.respuesta` deja de ser nulo. La entrada combina tres efectos que se ejecutan juntos:
  - `fadeIn(tween(350))`: aparición gradual durante 350 ms.
  - `scaleIn(initialScale = 0.88f)`: crecimiento desde el 88 % del tamaño, con un rebote elástico configurado mediante `spring`, `DampingRatioMediumBouncy` y `StiffnessLow`.
  - `slideInVertically`: desplazamiento desde 60 píxeles por debajo de la posición final, durante 350 ms.
- **Salida de la explicación:** la transición de salida está configurada con `fadeOut(tween(200))`. Al reintentar se limpia la respuesta y se habilita una nueva elección.
- **Indicador de progreso:** `LinearProgressIndicator` recibe un valor definido mediante `animateFloatAsState` y `tween(400)`. El valor objetivo se calcula como `(numeroPregunta - 1) / 5f`, según la pregunta actual.

Para observar la entrada de la explicación, inicia una partida y selecciona una alternativa. Usa el botón de reintento para volver a elegir y el de continuar, después de una respuesta correcta, para pasar a la siguiente pregunta. Las animaciones acompañan la explicación escrita; la validación de la respuesta y el avance siguen a cargo del ViewModel.

### Recursos nativos y permisos

Se integran dos recursos nativos del dispositivo:

1. **Audio:** `SonidosQuiz.kt` usa `SoundPool` y `AudioAttributes` de Android para reproducir efectos locales de `res/raw/` según la respuesta y al finalizar. `AppNavigation.kt` comparte el reproductor entre pantallas y libera sus recursos al salir de la composición. No necesita permiso de micrófono ni graba audio.
2. **Vibración:** `VibradorNativo.kt` utiliza `VibratorManager` desde Android 12 y `Vibrator` en versiones anteriores. Emite una vibración de 140 ms al responder correctamente y comprueba que el dispositivo tenga vibrador.

[AndroidManifest.xml](app/src/main/AndroidManifest.xml) declara `android.permission.VIBRATE` para la vibración y `android.permission.INTERNET` para la API y la fotografía. Estos permisos no requieren un diálogo de autorización en tiempo de ejecución. La vibración se comprueba mejor en un teléfono físico; los sonidos dependen del volumen multimedia.

### Cuentas de prueba

Puedes ingresar con cualquiera de estas dos cuentas:

- Correo: `ro.callealta@duocuc.cl`. Contraseña: `hola1234`.
- Correo: `ed.bray@duocuc.cl`. Contraseña: `hola1234`.

Las dos abren el mismo juego. Están escritas en el código para probar la aplicación; no hay registro de usuarios ni conexión a un servidor de autenticación.

### Cómo ejecutar la aplicación

1. Clona este repositorio o descarga y descomprime su código fuente.
2. En Android Studio, selecciona **Open** y abre la carpeta que contiene `settings.gradle.kts`, `build.gradle.kts` y `app`.
3. Espera a que termine la sincronización de Gradle. La primera configuración puede necesitar conexión a internet para descargar herramientas y dependencias.
4. Instala los componentes del SDK que Android Studio solicite. El proyecto está configurado con **compileSdk y targetSdk 37**, **minSdk 24** y un **JDK 25 para el proceso de Gradle**, indicado en `gradle/gradle-daemon-jvm.properties`.
5. Selecciona un emulador o un teléfono con **Android 7.0 (API 24) o superior**. Para un teléfono físico, habilita la depuración USB o vincúlalo mediante depuración inalámbrica.
6. Selecciona la configuración `app`, elige el dispositivo y pulsa Run.
7. Inicia sesión con una cuenta de prueba y pulsa **Comenzar**.

Para escuchar los efectos, comprueba el volumen multimedia del dispositivo y, si usas un emulador, la salida de audio del computador.

### Organización del código

El código principal está en `app/src/main/java/cl/duoc/aprendiendoturco/`:

- `data/`: repositorios de preguntas y recompensa.
- `data/demo/`: preguntas, alternativas y contextos locales de la historia.
- `data/remote/`: interfaz de la API y cliente Retrofit.
- `data/model/`: modelo de la respuesta JSON de Dog CEO.
- `model/`: datos del formulario, preguntas, alternativas y estados del quiz y de la recompensa.
- `viewmodel/`: validación del inicio de sesión, manejo de la partida y estados de carga de la recompensa.
- `navigation/`: rutas y navegación entre pantallas.
- `ui/screens/`: pantallas con Jetpack Compose.
- `ui/theme/`: colores, tipografía y tema.
- `ui/utils/`: reproducción de efectos, vibración y utilidad de tamaño de ventana.

Los efectos están en `app/src/main/res/raw/` y las pruebas unitarias en `app/src/test/`.

### Pruebas unitarias

Las pruebas locales están en `app/src/test/java/cl/duoc/aprendiendoturco/`:

- `LoginViewModelTest`: acceso con las dos cuentas, rechazo de campos vacíos y credenciales incorrectas, normalización del correo y limpieza de errores.
- `QuizViewModelTest`: tipos de respuesta, cambios de contexto según el camino elegido, bloqueo del avance ante errores, reintentos, final en la quinta pregunta y reinicio.
- `DogRepositoryTest`: método y ruta HTTP, lectura de la URL, rechazo de respuestas inválidas y reintento después de un error del servidor, usando MockWebServer.
- `DogRepositoryMockKTest`: respuesta exitosa, estado de error y rechazo de URL sin HTTPS, usando una API simulada con MockK.

Las pruebas de la API usan respuestas simuladas y no dependen de que Dog CEO esté disponible.

Desde la raíz del proyecto, en Windows:

```powershell
.\gradlew.bat testDebugUnitTest
```

En macOS o Linux:

```bash
./gradlew testDebugUnitTest
```

El informe HTML de las pruebas locales se genera en `app/build/reports/tests/testDebugUnitTest/index.html`.

También existen pruebas instrumentadas en `app/src/androidTest/`: `LoginScreenTest` comprueba los elementos del formulario y la presentación de errores; `ExampleInstrumentedTest` verifica el identificador de la aplicación. Requieren un emulador o teléfono conectado. En Windows se ejecutan con:

```powershell
.\gradlew.bat connectedDebugAndroidTest
```

Las pruebas unitarias no sustituyen la comprobación en un dispositivo: completar una partida, escuchar los sonidos, comprobar la vibración y probar la recompensa con y sin conexión.

### Alcance de esta versión

Es una versión de prueba. Las preguntas y cuentas están escritas en el código. El avance se mantiene en memoria y no se guarda después de cerrar el proceso de la aplicación. No graba la voz ni evalúa pronunciación.

La navegación utiliza actualmente la pantalla de bienvenida compacta para todos los tamaños. Los diseños específicos para tamaños medianos y grandes quedan pendientes.

### Recompensa con API REST

La pantalla final consulta `GET https://dog.ceo/api/breeds/image/random` mediante Retrofit y Gson. El cliente limita cada llamada a 15 segundos. La respuesta JSON contiene `status` y `message`; el repositorio exige `status = "success"` y una URL HTTPS con un host válido. `DogRepository` valida la respuesta y `DogRewardViewModel` mantiene los estados de carga, éxito y error. Coil descarga y muestra la fotografía. La consulta se inicia al entrar al final y no se repite por una recomposición o un giro de pantalla.

No requiere cuenta ni clave. Se necesita internet para la fotografía; si falla la consulta o la imagen, se ofrece reintentar y se puede volver al inicio de todas formas. Las pruebas de `DogRepositoryTest` usan un servidor local simulado, sin depender de la disponibilidad de Dog CEO.

### APK firmado en modo release

El archivo de entrega generado desde Android Studio es `app/release/app-release.apk`. Se puede copiar y entregar por separado del código fuente. El APK ya incorpora la firma digital; el archivo de claves no forma parte de la entrega.

Para volver a generarlo:

1. Abre **Build → Generate Signed App Bundle / APK** (el nombre puede variar ligeramente según la versión de Android Studio).
2. Selecciona **APK** y el módulo **app**.
3. Selecciona el archivo de claves existente (`.jks`), su alias y sus contraseñas. Para actualizar la misma app, conserva y utiliza la misma clave.
4. Selecciona la variante **release**, la carpeta de destino `app` y pulsa **Create**.
5. Al finalizar correctamente, usa **Locate** para encontrar `app/release/app-release.apk`.

La firma se introduce desde el asistente de Android Studio; no hay una configuración de firma release con contraseñas en el archivo Gradle del proyecto. Ejecutar `assembleRelease` por sí solo no garantiza un APK firmado con esa clave.

Para instalarlo, copia el APK a un teléfono con Android 7.0 o superior, ábrelo y autoriza la instalación desde esa fuente si Android lo solicita. Si ya existe una instalación con el mismo identificador pero una firma diferente, Android puede impedir la actualización; desinstala la versión de prueba anterior si corresponde, teniendo en cuenta que se eliminan sus datos.

Comprueba el inicio de sesión, la historia completa, los efectos nativos y la recompensa antes de la defensa. Sin conexión, las preguntas y efectos locales siguen disponibles; la fotografía requiere internet y dispone de manejo de error y reintento.

El `.gitignore` excluye APK, archivos `.jks`, `.keystore` y propiedades de claves. Conserva la clave y sus contraseñas de forma privada y con respaldo. El APK se entrega por separado; no es necesario versionarlo en Git.

### Relación con el encargo y el EFT

Esta entrega es un avance para el Examen Final Transversal, desarrollado en pareja. La relación siguiente corresponde a los criterios proporcionados en el encargo:

- **Dos o más recursos nativos:** audio con SoundPool y vibración mediante los servicios nativos de Android.
- **API externa:** recompensa de la pantalla final obtenida de Dog CEO mediante Retrofit.
- **Pruebas unitarias:** validación del acceso, reglas de avance de la historia y tratamiento de respuestas de la API.
- **APK firmado release:** procedimiento de generación y archivo instalable descritos en la sección anterior.
- **Documentación técnica:** tecnologías, arquitectura, estructura, permisos, API, ejecución, pruebas y distribución documentados en este README.
- **Contexto definido:** problemática simulada, público objetivo, objetivos y alcance descritos al inicio.

La pauta específica del EFT no estaba disponible al preparar esta documentación. Esta relación cubre los criterios conocidos del encargo y deberá contrastarse con dicha pauta cuando el docente la facilite.

## English

### About the project

Project for the Mobile Application Development course (DSY1105), Duoc UC.

Team members: Rodrigo Callealta and Eduardo Bray.

This is a game for Turkish speakers learning Spanish. Although the project folder is named AprendiendoTurco, the app teaches Spanish through Turkish. Story context and explanations are in Turkish, while answer choices are in Spanish. The initial screens include some bilingual labels.

### Context, problem and objectives

The project addresses a simulated problem: Turkish-speaking beginners need to practise everyday Spanish and understand when a response is warm, formal, inappropriate or based on a misunderstanding. Literal translation alone does not explain social context or Chilean expressions.

The target audience is Turkish speakers beginning to learn Spanish. The app offers a short interactive family conversation, Turkish instructions and explanations, Spanish dialogue and choices, and retries that preserve the current scene.

Its general objective is to support everyday Spanish comprehension through conversational choices. Specific objectives are to practise greetings, breakfast conversations, coffee requests, family cooperation and farewells; distinguish suitable tones; explain vocabulary and Chilean expressions; and provide visual, audio and haptic feedback with an image reward.

The current scope is a five-question practice story, rather than a complete course or a certified language assessment.

### Story and gameplay

The player is Juan, who is married to Ana and has three children. The family has recently moved, and Juan works double shifts. Before leaving for work, he completes a conversation with his family.

The story contains five questions with four choices each:

1. Greeting someone after waking up.
2. Talking about sleep and suggesting breakfast.
3. Asking for coffee.
4. Helping wake up the children.
5. Saying goodbye before leaving for work.

Each question includes:

- A valid, warm or affectionate response.
- A valid, more formal response.
- A response that is rude in that situation and introduces a Chilean expression.
- An incorrect response based on a vocabulary or situational mix-up.

Both valid responses allow the player to continue. The chosen response changes the next question's context. Players can combine warm and formal responses within the same game. Inappropriate responses display an explanation and allow another attempt.

### Features

- Sign-in with two test accounts and error messages.
- Welcome, introduction, quiz and completion screens.
- Turkish translations and explanations for all twenty answer choices.
- An AnimatedVisibility explanation animation with fading, spring scaling and vertical movement, plus an animated progress indicator.
- Four response-specific sounds and a marimba when entering the completion screen.
- A short vibration for correct responses on devices with a vibrator.
- A dog photo reward from Dog CEO after completing the story, paired with “Perro — Köpek” vocabulary.
- A button to return home and start a new game.

The app is written in Kotlin with Jetpack Compose and Material 3. Models and ViewModels separate data, logic and screens. It uses StateFlow for state, Navigation Compose for navigation and SoundPool for sounds.

### Technical architecture and native resources

The project uses Kotlin, Compose, Material 3, ViewModel, StateFlow and Navigation Compose. Screens display state and forward actions to ViewModels, which use repositories. `QuizRepository` reads local questions from `DemoQuizDataSource`; `DogRepository` validates responses from a Retrofit service. Coil displays the image.

The build uses Android Gradle Plugin 9.3.3, Gradle 9.5.0, compile/target SDK 37, minimum SDK 24 and app version 1.0. Gradle's daemon uses JDK 25, while Java source and target compatibility are set to Java 11. See `app/build.gradle.kts` and `gradle/libs.versions.toml` for dependencies.

Two native resources are integrated:

- **Audio:** `SonidosQuiz.kt` uses Android SoundPool and AudioAttributes to play local effects. Navigation shares the player and releases it when disposed.
- **Vibration:** `VibradorNativo.kt` uses VibratorManager on Android 12 or newer and Vibrator on older versions. A correct answer triggers a 140 ms vibration if hardware is available.

The manifest declares INTERNET for the API/image and VIBRATE for haptic feedback. Neither requires a runtime permission prompt. The app does not record audio. Check vibration on a physical phone and sounds with the media volume enabled.

### Interface animations

Animations use Jetpack Compose in [PreguntaScreen.kt](app/src/main/java/cl/duoc/aprendiendoturco/ui/screens/PreguntaScreen.kt). They highlight feedback after an answer is selected and display activity progress.

- **Feedback entrance:** `AnimatedVisibility` shows the feedback block when `estado.respuesta` is no longer null. Its entrance combines three simultaneous effects:
  - `fadeIn(tween(350))`: a gradual appearance over 350 ms.
  - `scaleIn(initialScale = 0.88f)`: growth from 88% of the final size, with a spring bounce using `DampingRatioMediumBouncy` and `StiffnessLow`.
  - `slideInVertically`: movement from 60 pixels below the final position over 350 ms.
- **Feedback exit:** the exit transition is configured with `fadeOut(tween(200))`. Retrying clears the selected answer and enables another choice.
- **Progress indicator:** `LinearProgressIndicator` receives a value defined through `animateFloatAsState` and `tween(400)`. Its target value is `(numeroPregunta - 1) / 5f`, based on the current question.

To observe the feedback entrance, start a game and select an answer. Retry to choose again, or continue after a correct answer to reach the next question. Animations support the written explanation; answer validation and progression remain the ViewModel's responsibility.

### Test accounts

Use either account:

- Email: `ro.callealta@duocuc.cl`. Password: `hola1234`.
- Email: `ed.bray@duocuc.cl`. Password: `hola1234`.

Both accounts access the same game. These are hardcoded demonstration credentials. There is no user registration or server-based authentication.

### Running the application

1. Clone this repository or download and extract its source code.
2. In Android Studio, choose **Open** and select the folder containing `settings.gradle.kts`, `build.gradle.kts` and `app`.
3. Wait for Gradle sync to finish. Initial setup may require internet access to download tools and dependencies.
4. Install any SDK components requested by Android Studio. The project uses **compileSdk and targetSdk 37**, **minSdk 24**, and **JDK 25 for the Gradle process**, as specified in `gradle/gradle-daemon-jvm.properties`.
5. Select an emulator or a phone running **Android 7.0 (API 24) or later**. For a physical phone, enable USB debugging or pair it using wireless debugging.
6. Select the `app` run configuration, choose the device and press Run.
7. Sign in with a test account and press **Comenzar / Başla**.

To hear the effects, check the device's media volume and, when using an emulator, the computer's audio output.

### Code organization

Main source code is located in `app/src/main/java/cl/duoc/aprendiendoturco/`:

- `data/`: repositories; `data/demo/`: local story content; `data/remote/`: API service and Retrofit client; `data/model/`: JSON response model.
- `model/`: form data, questions, answer choices, quiz state and reward state.
- `viewmodel/`: sign-in validation, quiz logic and reward loading state.
- `navigation/`: routes and navigation.
- `ui/screens/`: Jetpack Compose screens.
- `ui/theme/`: colors, typography and theme.
- `ui/utils/`: sound playback, vibration and window-size utility.

Sound effects are in `app/src/main/res/raw/`. Unit tests are in `app/src/test/`.

### Unit tests

Local tests cover test-account validation (`LoginViewModelTest`), story branches, retries and completion of the fifth question (`QuizViewModelTest`), and API endpoint/response validation and error recovery (`DogRepositoryTest` and `DogRepositoryMockKTest`). They use JUnit 4, MockWebServer, MockK and coroutine test utilities. API tests use simulated responses rather than the live service.

From the project root on Windows:

```powershell
.\gradlew.bat testDebugUnitTest
```

On macOS or Linux:

```bash
./gradlew testDebugUnitTest
```

Local test reports are generated at `app/build/reports/tests/testDebugUnitTest/index.html`. Instrumented tests in `app/src/androidTest/` check login UI elements, error messages and the application ID. Run `.\gradlew.bat connectedDebugAndroidTest` on Windows with an emulator or phone connected.

Unit tests do not replace checking a complete game, audio, vibration and reward behaviour with and without internet on a device.

### Current scope

This is a trial version. Questions and accounts are defined in code. Progress is kept in memory and is not saved after the application process closes. The app does not record voice or assess pronunciation.

Navigation currently uses the compact welcome screen at every window size. Dedicated medium and expanded layouts remain pending.

### External API reward

The final screen requests `GET https://dog.ceo/api/breeds/image/random` through Retrofit 2.11.0 and Gson, with a 15-second call timeout. The repository requires `status = "success"` and a valid HTTPS image URL in `message`. DogRewardViewModel exposes loading, success and error states; Coil 3.3.0 loads the image.

No account or API key is required. The image is paired with “Perro — Köpek”. A failed request or image load offers retry without blocking return to the home screen. The ViewModel retains the reward across recomposition and rotation; game content remains available offline, while a new reward image requires internet.

### Signed release APK

The delivery file generated through Android Studio is `app/release/app-release.apk`. To generate it again, open **Build → Generate Signed App Bundle / APK**, choose **APK** and module **app**, select the existing keystore and alias, enter the passwords, choose **release**, set the destination to `app` and press **Create**. Use **Locate** when the build completes.

The APK contains the digital signature. Keep the keystore and passwords private and backed up; use the same signing key for future updates. Signing is supplied through the Android Studio wizard, not a committed Gradle signing configuration. Running `assembleRelease` alone does not guarantee signing with this key.

Copy the APK to an Android 7.0 or newer phone, open it and allow installation from that source if prompted. An existing installation signed with a different key can block an update; if appropriate, uninstall the previous test version, which removes its data. Check login, the full story, native effects and reward before the presentation.

The repository ignores APKs, keystores and key properties. Deliver the APK separately from the source code.

### Assignment and EFT context

This pair project is an advance towards the Examen Final Transversal (EFT). It documents the assignment's known criteria: native audio and vibration, an external API, local business-logic tests, a signed release APK, technical documentation, and a defined problem, audience, objectives and scope.

The separate EFT rubric was not available when preparing this document. Alignment with any additional criteria must be checked when the instructor provides it.
