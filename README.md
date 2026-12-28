[README.md](https://github.com/user-attachments/files/36941996/README.md)
# Steghide GUI 1.4

Interfaz en español para Windows que permite guardar un archivo cifrado en una copia de una foto JPG y recuperarlo con contraseña. La foto original se conserva.

## Inicio rápido

Necesitas Windows de 64 bits y .NET Framework 4.8. Descomprime `SteghideGUI-1.4-Windows.zip` y abre `SteghideGUI.exe`.

1. En **Ocultar archivo**, elige una foto JPG como portada y selecciona el archivo que quieres guardar, por ejemplo, un PDF.
2. Marca **Adjunto cifrado en JPG** y escribe dos veces una contraseña única de al menos 10 caracteres.
3. Pulsa **Ocultar y guardar copia** y elige un nombre nuevo.

Para recuperar el archivo, abre **Extraer archivo**, selecciona la copia, escribe la contraseña y pulsa **Extraer y guardar**.

> El adjunto cifrado se añade al final del JPG y es detectable. Envía la copia como documento para evitar que una aplicación recomprima la foto y elimine el adjunto.

## Steghide clásico (opcional)

Para ocultar datos en archivos JPG, BMP, WAV o AU, coloca la carpeta de [Steghide para Windows](https://steghide.sourceforge.net/) junto a la aplicación. Debe contener `steghide\steghide.exe` y sus DLL. Desmarca **Adjunto cifrado en JPG** para usar este modo.

La capacidad depende de la portada. El motor clásico recibe la contraseña como argumento y otros procesos locales podrían verla.

## Compilar y probar

Desde PowerShell 7, en la carpeta del proyecto, ejecuta estos comandos.

```powershell
.\Compilar.ps1
.\Pruebas.ps1
```

[Ver las 26 pruebas locales y sus resultados](PRUEBAS.md)
