

# nextjs-membership-lounge

Un proyecto de ejemplo que utiliza Next.js. El proyecto muestra cómo restringir el acceso a los contenidos de tu sitio web a los usuarios que posean tus NFTs.

Este proyecto demuestra cómo puedes validar si una billetera posee un NFT específico en el lado del cliente y en el lado del servidor utilizando nuestro SDK.


**Validación de Propiedad de NFT**

Para validar la propiedad del NFT en el **lado del servidor**, el cliente deberá firmar un mensaje con su clave privada para enviarlo al servidor.

Para la validación en el **lado del cliente**, puedes verificar la propiedad directamente en la blockchain utilizando la billetera conectada.

## Recorrido por las Páginas
**1. `pages/_app.tsx`**

Configuración de los proveedores de contexto `web3-react` y `chakra-ui`.


**2. `pages/index.tsx`**

Una página sencilla que muestra los detalles del NFT necesario para acceder a la sala privada.

Incluye un botón `Wallet Connect` y solo funciona si tu billetera Metamask está conectada a la red `Polygon`. 
Después de conectar tu billetera, verás un botón para `Intentar Entrar a la Sala Privada` que utiliza la firma de mensajes de Ethereum para autenticar y validar la propiedad del NFT requerido. 

Si tienes el NFT requerido en tu billetera, también verás una sección de contenido privado en la página. (enlace privado de Discord 😏) 


**3. `pages/lounge.tsx`**

Página restringida de sala de miembros que solo es accesible para billeteras con el NFT específico. Esto utiliza autenticación y validación en el lado del servidor.

Para acceder a la página de la sala, es necesario pasar `signature` en los parámetros de consulta firmado, indicando que deseas acceder a la sala, junto con un código de un solo uso.

Si la billetera firmante posee el NFT requerido, renderizará la página con marcas de agua (firma e información de la billetera). De lo contrario, redirigirá al usuario de vuelta a `/index.tsx`. 


**4. `pages/api/request_access.ts`**

Genera un código de un solo uso para el sitio web para la autenticación de la billetera y el acceso a la sala.

### Nota Importante
Asegúrate de que el `nonce` se utilice realmente una sola vez y tenga fecha de expiración para prevenir ataques. 


### Dependencias del Proyecto de Ejemplo
- **Next.js**: Framework de React.
- **ethers**: Para interacciones web3 de bajo nivel.
- **@3rdweb/sdk**: SDK de thirdweb para interactuar fácilmente con contratos.
- **@web3-react/core**, **@web3-react/injected-connector**: Para web3 en React y Wallet Connect.
- **@chakra-ui/react**: Para la interfaz de usuario (UI).
