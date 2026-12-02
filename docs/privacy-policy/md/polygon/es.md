# Política de Privacidad (Polygon Wallet)

_Última actualización: 2 de diciembre de 2026_

Esta Política de Privacidad se aplica a **Polygon Wallet** (nombre de paquete `com.normidar.polygon`, "la App"), una billetera de autocustodia para la red Polygon PoS publicada en Google Play y en la App Store por el desarrollador **normidar** ("nosotros"). La App es una aplicación independiente y no ha sido creada por Polygon Labs ni está afiliada a ella. Esta política explica qué información maneja la App y cómo lo hace.

## 1. Información que recopilamos

**No recopilamos información de identificación personal**, como su nombre, dirección o número de teléfono, y la App no tiene cuentas de usuario.

La App maneja la siguiente información:

- **Clave privada y frase de recuperación**: se crean o importan en su dispositivo, se cifran y se guardan únicamente en él (Llavero de iOS / Android Keystore). Nunca se envían a nosotros ni a nadie más.
- **Dirección de la billetera y datos de la blockchain**: para mostrar sus saldos e historial y enviar transacciones, la App envía su dirección pública y las transacciones que usted firma a los servicios de blockchain indicados en la sección 4. La información de una blockchain pública (direcciones, saldos, transacciones) es pública por naturaleza y cualquiera puede verla.
- **Datos de uso de la App**: Firebase Analytics recopila estadísticas agregadas sobre el uso de las funciones (por ejemplo, qué pantallas se abren y qué acciones se realizan), junto con un identificador de instancia de la App e información básica del dispositivo (modelo, versión del sistema operativo, idioma y país aproximado). Nunca incluye direcciones de billetera, claves privadas, frases de recuperación ni importes de transacciones. Puede desactivarlo en cualquier momento en Ajustes.
- **Información de fallos**: si la App falla, Firebase Crashlytics recopila el tipo y la ubicación del fallo, junto con el modelo del dispositivo y la versión del sistema operativo. Nunca incluye el texto de los mensajes de error ni nada de lo que usted haya introducido. Al desactivar las estadísticas en Ajustes, esto también se desactiva.
- **Cámara**: se usa solo para escanear códigos QR, en su dispositivo. Las imágenes no se guardan ni se envían.
- **Autenticación biométrica o del dispositivo**: la gestiona el sistema operativo de su dispositivo. La App solo recibe si la autenticación tuvo éxito.

## 2. Cómo usamos la información

- Para ofrecer las funciones de la billetera (mostrar saldos e historial, enviar tokens, conectarse a dApps)
- Para entender qué funciones se usan y así mejorar la App
- Para encontrar y corregir errores y mejorar la estabilidad

## 3. Almacenamiento y uso compartido de datos

- Su clave privada, su frase de recuperación y sus ajustes se guardan solo en su dispositivo. No operamos ningún servidor que los almacene.
- No vendemos su información. Aparte de los proveedores de servicios indicados en la sección 4 y de las dApps a las que usted decida conectarse, no compartimos información con terceros.

## 4. Servicios de terceros

- **Nodos RPC de Polygon**: los puntos de acceso RPC públicos (dRPC, PublicNode, Tenderly, 1RPC), o una URL RPC personalizada que usted añada, reciben su dirección de billetera y las transacciones que envía, para leer saldos y difundir transacciones.
- **API de Etherscan** (Etherscan): recibe su dirección de billetera para consultar su historial de transacciones. Política de privacidad: <https://etherscan.io/privacyPolicy>
- **WalletConnect** (Reown): al conectarse a una dApp, las solicitudes de conexión se retransmiten a través de la red WalletConnect, y su dirección de billetera solo se comparte con la dApp después de que usted apruebe la conexión. Nada se firma sin su confirmación. Política de privacidad: <https://reown.com/privacy-policy>
- **CoinGecko**: la App obtiene el precio de POL para mostrar valores en moneda fiduciaria. No se envía información de la billetera.
- **Firebase Analytics / Firebase Crashlytics** (Google LLC): estadísticas de uso e informes de fallos, como se describe en la sección 1. Política de privacidad: <https://policies.google.com/privacy>
- **Google Play / App Store**: la App consulta a la tienda si hay versiones más recientes de la App.

Cada servicio trata los datos que recibe conforme a su propia política de privacidad. Las solicitudes a estos servicios se envían por conexiones cifradas (HTTPS); un RPC personalizado con HTTP sin cifrar solo se acepta para una dirección de red local.

## 5. Sus opciones y eliminación de datos

- Puede desactivar las estadísticas de uso y los informes de fallos en Ajustes en cualquier momento.
- Puede eliminar los datos de la billetera del dispositivo desde la App o desinstalando la App. Haga primero una copia de seguridad de su frase de recuperación: no podemos recuperarla por usted.
- Nadie puede eliminar las transacciones ya registradas en la blockchain.
- Como no conservamos ninguna cuenta ni datos personales, no hay nada que debamos corregir o eliminar. Si tiene alguna pregunta, contáctenos.

## 6. Privacidad de los menores

La App no está dirigida a menores de 13 años y no recopilamos a sabiendas información personal de ellos.

## 7. Cambios en esta política

Podemos actualizar esta Política de Privacidad de vez en cuando. Los cambios se publicarán en esta página.

## 8. Contacto

- **App**: Polygon Wallet (`com.normidar.polygon`)
- **Desarrollador**: normidar
- **Correo electrónico**: normidar7@gmail.com
