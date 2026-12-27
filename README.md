# portada-diaria

Copia diaria de la portada pública del [Banco Central de Venezuela](https://www.bcv.org.ve/), tal como llega, en `portada.html`. No es un sitio oficial del BCV. La fuente es siempre su página.

El trabajo `.github/workflows/lector.yml` corre cada hora, en el minuto 7 (GitHub puede retrasarlo o saltarse alguna) y también a mano: **Actions → Lector → Run workflow**. Comprueba el certificado, pide la página y la guarda si cambió. No la interpreta, no usa claves y, si algo falla, deja la copia anterior como estaba.

## Si una corrida sale en rojo

Abre la corrida: el paso en rojo dice qué falló.

- **«Pedir la portada», con salida 60.** El BCV cambió de certificado. El registro muestra el emisor nuevo, sus fechas y la dirección de su certificado («CA Issuers»). Si el certificado está vencido, solo queda esperar a que el BCV lo renueve. Si el emisor es otro:
  1. Descarga el certificado intermedio del sitio oficial de ese emisor, no de otro lugar.
  2. Pásalo a formato PEM si viene en DER: `openssl x509 -inform DER -in descargado.crt -out intermedio.pem`.
  3. Compara su huella con la que publica el emisor: `openssl x509 -in intermedio.pem -noout -fingerprint -sha256`.
  4. Reemplaza `intermedio.pem` y la línea `HUELLA` de `lector.yml` en un mismo cambio, y lanza el trabajo a mano.
- **«Pedir la portada», con otra salida u otro código.** El BCV no contestó o contestó un error. Suele arreglarse solo en la corrida siguiente.
- **«Comprobar la huella» o «Comprobar el intermedio».** `intermedio.pem` cambió sin su huella, o ya no lo firma una raíz conocida. Vuelve a la versión anterior del archivo o sigue los pasos de arriba.
- **«Guardar la portada».** Revisa en **Settings → Actions → General** que las acciones puedan escribir, y vuelve a lanzarlo.

Nunca se arregla apagando la verificación del certificado.

## Si no hay corridas

GitHub apaga los trabajos programados tras 60 días sin actividad en el repositorio. Se encienden otra vez en **Actions → Lector → Enable workflow**.

## Antes de cambiar un nombre

La dirección `https://raw.githubusercontent.com/Artmabel/portada-diaria/main/portada.html` depende del nombre de la cuenta y del repositorio. Cambia primero la dirección en todo lo que la lea, y después el nombre: el nombre viejo queda libre para cualquiera.

Solo escriben aquí las cuentas del dueño, con verificación en dos pasos.
