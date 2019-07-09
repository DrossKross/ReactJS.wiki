Este es un manual de como configurar el proyecto en la maquina local.
1. Clonarse el mismo
2. Confirmar que en el archivo android/gradle.propeties tiene la linea "org.gradle.java.home=C:\\Program Files\\Java\\jdk1.8.0_144" y que esta linea este apuntando al directorio correcto.
3. Confirmar que en el archivo android/local.propeties tiene la variable "sdk.dir=C\:\\Users\\guido\\AppData\\Local\\Android\\Sdk" y que esta apunta al lugar correcto.
4. Ir a la carpeta raiz del proyecto y darle "react-native run-android" y listo
5. Si te tira un error, hay que ir a la carpeta android y correr este comando "gradlew clean" y despues volver y correr el comando del paso 4.