Welcome to the FbCMD4j wiki!

# Acerca de la aplicación:
Esta aplicación fue creada con fines educativos para la evidencia del curso computacion en java de la universidad tecmilenio

# Proyecto

![](https://github.com/v3nd3ta/FbCMD4j/blob/Imagenes/Captura%20de%20pantalla%20(212).png)
![](https://github.com/v3nd3ta/FbCMD4j/blob/Imagenes/Captura%20de%20pantalla%20(213).png)
![](https://github.com/v3nd3ta/FbCMD4j/blob/Imagenes/Captura%20de%20pantalla%20(214).png)
### Clases
Clase: org.fbcmd4j.Main
-Es la clase principal donde esta el menú para que el usuario lo utilice

### Variables

--Logger login Es la instancia de la clase Log4j2.
-String C_Dir Es el nombre de la carpeta de configuración.
-String C_File Es el nombre del archivo de configuración.

### Métodos

-void main(String[] args) Es el metodo principal para interactuar con el usuario.

-void askToSaveFile(String fileName, ResponseList<Post> posts, Scanner scan) Método que pregunta al usuario si guardara post y la cantidad a guardar

### org.fbcmd4j.utils.Utils
Clase para la conexión con el API de Facebook.

### Variables

Logger login Instancia de la clase Log4j2.

### Métodos

-Properties loadConfigFile(String folderName, String fileName Metodo que carga las propiedades del archivo fbcmd4j.properties.

-void configTokens(String folderName, String fileName, Properties props, Scanner scanner) Método para obtener el 'acces_token' que da los permisos para la conexión con Facebook.

-void saveProperties(String folderName, String fileName, Properties props) Genera el archivo de configuracion.

-Facebook configFacebook(Properties props) Método para inicializar la conexión con Facebook utilizando las propiedades dentro del archivo de configuración del metodo void saveProperties(String folderName, String fileName, Properties props).

-void printPost(Post p) Metodo para imprimir un Post.

-void postStatus(String msg, Facebook fb) Publica un estado en Facebook.

-void postLink(String link, Facebook fb) Publica un link en Facebook.

-String savePostsToFile(String fileName, List<Post> posts) Guarda la información de los Posts en un archivo de texto.


# Guías

### Para clonar el repositorio

- git clone https://github.com/v3nd3ta/FbCMD4j.git

### Para importar a Eclipse

Dar clic en File -> Import -> Existing Projects into Workspace.
Seleccionar la carpeta donde se clonó el proyecto.

### Para exportar .jar

-Dar clic derecho al proyecto en Eclipse.
-Seleccionar Export -> Runnable JAR file.

### Para ejecutar .jar

-Abrir la carpeta bin.
-Abrir la terminal como administrador en Windows.
-Navegar a la carpeta fbcmd4j/bin donde se encuentra el archivo fbcmd4j.jar.
-Ejecutar el comando java -jar fbcmd4j.jar.

