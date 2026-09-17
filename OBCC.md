# Diagrama de requerimientos


<a href="https://drive.google.com/uc?export=view&id=1TBgJv3badA8VyZRGaqvGmio7RpWiqCqI"><img src="https://drive.google.com/uc?export=view&id=1TBgJv3badA8VyZRGaqvGmio7RpWiqCqI" align="center" height="500px" title="Click to enlarge picture" />



# Dispositivos electrónicos

## Microcontrolador (STM32L073RZ)

### Ubicación en el laboratorio
Caja C (pequeña)

### Datasheet/Manuales

| **Enlace**| **Descripción**|
|---------------|---------------|
| [Especificaciones de producto](https://drive.google.com/file/d/1oHNIPgKPn1SCHjLpkQ8qbCmZmj6Xt77C/view?usp=drive_link) | Características eléctricas, pinout, descripción funcional |
| [Manual de programación](https://drive.google.com/file/d/1-1_Mjx7QAxjX9PSP7bnwrft5AEabB0Pf/view?usp=drive_link)  | Protocolos de comunicación, descripciones detalladas de comandos |
| [Manual de referencia](https://drive.google.com/file/d/19qqSEkkOy_1UFe5nq84T02QNPmys_MI0/view?usp=drive_link) | Descripción detallada de los componentes de la tarjeta |


### Imágenes (Click para expandir)

| **Vista general** |**Diagrama**|
|---------------|---------------|
| <a href="https://drive.google.com/uc?export=view&id=1Yx6oohc3rRNLQDs3MgAOVunlSxF73zOo"><img src="https://drive.google.com/uc?export=view&id=1Yx6oohc3rRNLQDs3MgAOVunlSxF73zOo" align="center" width="200px" height="200px" title="Click to enlarge picture" /> | <a href="https://drive.google.com/uc?export=view&id=1AY-6VafeCyoR8dql88W10CmWgVyMlfYM"><img src="https://drive.google.com/uc?export=view&id=1AY-6VafeCyoR8dql88W10CmWgVyMlfYM" align="center" width="200px" height="200px" title="Click to enlarge picture" /> |


### Recursos adicionales

| **Enlace**| **Descripción**|
|---------------|---------------|
| [Tienda ST](https://www.st.com/en/microcontrollers-microprocessors/stm32l073rz.html#documentation) | Enlace de la tienda de la tarjeta con toda la documentación|
| [STM32Cube para VS Code](https://www.st.com/content/st_com/en/stm32-mcu-developer-zone/software-development-tools/stm32cubevscode.html) | Extensión del IDE para VS Code |
| [IDE](https://www.st.com/en/development-tools/stm32cubeide.html) | Enlace de descarga para el IDE de STM |
| [STM32duino](https://github.com/stm32duino) | Repositorio para uso con Arduino |
| [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html) | Drivers y otras cosas para compatibilidad |


### Tutoriales

| **Introducción a la tarjeta** |**STM32Cube con VSCode**|
|---------------|---------------|
| <a href="http://www.youtube.com/watch?feature=player_embedded&v=hyZS2p1tW-g" target="_blank"><img src="http://img.youtube.com/vi/hyZS2p1tW-g/0.jpg" alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=aWMni01XGeI" target="_blank"><img src="http://img.youtube.com/vi/aWMni01XGeI/0.jpg" alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>|










## Módulo de radio (RFM69HCW)

### Ubicación en el laboratorio
Caja D


### Datasheet/Manuales

| **Enlace**| **Descripción**|
|---------------|---------------|
| [Especificaciones de producto](https://drive.google.com/file/d/1YFpLwyxajKDYiL6zu7yKoe1eymjd0sgJ/view?usp=drive_link) | Características eléctricas, pinout, descripción funcional |
| [Descripción pinout](https://learn.adafruit.com/adafruit-rfm69hcw-and-rfm96-rfm95-rfm98-lora-packet-padio-breakouts/pinouts) | Descripción detallada de cada uno de los pines |
| [Librería compatible con STM32](https://github.com/brainelectronics/RFM69-STM32) | Librería para implementar RFM69 con STM32 |


### Imágenes (Click para expandir)

| **Vista general** |**Diagrama**|
|---------------|---------------|
| <a href="https://drive.google.com/uc?export=view&id=1W3T9y9mLZSseq9jcD3meytx0_Wr5_Sql"><img src="https://drive.google.com/uc?export=view&id=1W3T9y9mLZSseq9jcD3meytx0_Wr5_Sql" align="center" width="200px" height="200px" title="Click to enlarge picture" /> | <a href="https://drive.google.com/uc?export=view&id=1XuuWfiSRrMR5q85oajqNlcZULo42j84G"><img src="https://drive.google.com/uc?export=view&id=1XuuWfiSRrMR5q85oajqNlcZULo42j84G" align="center" width="200px" height="200px" title="Click to enlarge picture" /> |


### Recursos adicionales

| **Enlace**| **Descripción**|
|---------------|---------------|
| [Tienda Adafruit](https://www.adafruit.com/product/3071?srsltid=AfmBOooIsMCGFU1YKaBhjw8Gm1xZHD8l7b30-fEqIbVN_4WnecORwDSs) | Enlace de la tienda del módulo con toda la documentación|
| [Implementación con Arduino](https://www.tecneu.com/blogs/tutoriales-de-electronica/tutorial-uso-del-modulo-rfm69hcw-con-arduino) | Implementación en código con Arduino. Investigar cómo se puede traducir a la tarjeta STM32 |


### Tutoriales
| **Introducción a la tarjeta** |**Tutorial con Arduino**|
|---------------|---------------|
| <a href="http://www.youtube.com/watch?feature=player_embedded&v=ZIBbn3dTtm4" target="_blank"><img src="http://img.youtube.com/vi/ZIBbn3dTtm4/0.jpg" alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=3cDgH9U6aOY" target="_blank"><img src="http://img.youtube.com/vi/3cDgH9U6aOY/0.jpg" alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>|



## Módulo LTE (SIM7600G-H)


### Ubicación en el laboratorio
Caja D


### Datasheet/Manuales

| **Enlace**| **Descripción**|
|---------------|---------------|
| [Especificaciones de producto](https://drive.google.com/file/d/1YFpLwyxajKDYiL6zu7yKoe1eymjd0sgJ/view?usp=drive_link) | Características eléctricas, pinout, descripción funcional |
| [Descripción pinout](https://learn.adafruit.com/adafruit-rfm69hcw-and-rfm96-rfm95-rfm98-lora-packet-padio-breakouts/pinouts) | Descripción detallada de cada uno de los pines |
| [Librería compatible con STM32](https://github.com/brainelectronics/RFM69-STM32) | Librería para implementar RFM69 con STM32 |


### Imágenes (Click para expandir)

| **Vista general** |**Diagrama**|
|---------------|---------------|
| <a href="https://drive.google.com/uc?export=view&id=1W3T9y9mLZSseq9jcD3meytx0_Wr5_Sql"><img src="https://drive.google.com/uc?export=view&id=1W3T9y9mLZSseq9jcD3meytx0_Wr5_Sql" align="center" width="200px" height="200px" title="Click to enlarge picture" /> | <a href="https://drive.google.com/uc?export=view&id=1XuuWfiSRrMR5q85oajqNlcZULo42j84G"><img src="https://drive.google.com/uc?export=view&id=1XuuWfiSRrMR5q85oajqNlcZULo42j84G" align="center" width="200px" height="200px" title="Click to enlarge picture" /> |


### Recursos adicionales

| **Enlace**| **Descripción**|
|---------------|---------------|
| [Tienda Adafruit](https://www.adafruit.com/product/3071?srsltid=AfmBOooIsMCGFU1YKaBhjw8Gm1xZHD8l7b30-fEqIbVN_4WnecORwDSs) | Enlace de la tienda del módulo con toda la documentación|
| [Implementación con Arduino](https://www.tecneu.com/blogs/tutoriales-de-electronica/tutorial-uso-del-modulo-rfm69hcw-con-arduino) | Implementación en código con Arduino. Investigar cómo se puede traducir a la tarjeta STM32 |








## Módulo TNC (NinoTNC N9600A4r3)

### Materiales complementarios

| **Elemento**| **Descripción**| **Imagen** |
|---------------|---------------|---------------|
| [Cable VGA (Hembra) - 2 pin K type AUX (Macho)](https://es.aliexpress.com/item/1005004807610571.html?gatewayAdapt=glo2esp) | Conector Baofeng a TNC | <a href="https://drive.google.com/uc?export=view&id=1VStCFckOwwfsln9AErODvDl20uzHQ6ZN"><img src="https://drive.google.com/uc?export=view&id=1VStCFckOwwfsln9AErODvDl20uzHQ6ZN" align="center" width="200px" height="200px" title="Click to enlarge picture" /> |
| [Adaptador VGA gender-changer](https://es.aliexpress.com/item/32845888202.html) | Adaptador para poder conectar las dos entradas VGA hembra | <a href="https://drive.google.com/uc?export=view&id=1xHATappRsRmGW3skCTCl09rK0H0wAhsI"><img src="https://drive.google.com/uc?export=view&id=1xHATappRsRmGW3skCTCl09rK0H0wAhsI" align="center" width="200px" height="200px" title="Click to enlarge picture" /> |

* Cable VGA (Hembra) - 2 pin K type AUX (Macho)
* USB A (Macho) - USB B (Macho)


### Ubicación en el laboratorio
Caja Proyecto GST

### Datasheet/Manuales

| **Enlace**| **Descripción**|
|---------------|---------------|
| [Página principal](https://tarpn.net/t/nino-tnc/n9600a/n9600a4r3/n9600a4r3-assembly.html) | Guía de ensamblaje y uso |
| [Manual de operación](https://tarpn.net/t/nino-tnc/n9600a/n9600a_operation.html) | Manual |

### Imágenes (Click para expandir)

| **Vista general** |**Diagrama**|
|---------------|---------------|
| <a href="https://drive.google.com/uc?export=view&id=1YKrIho6XLwOD7zH2yI2WEqt9W1EJK6zN"><img src="https://drive.google.com/uc?export=view&id=1YKrIho6XLwOD7zH2yI2WEqt9W1EJK6zN" align="center" width="200px" height="200px" title="Click to enlarge picture" /> | <a href="https://drive.google.com/uc?export=view&id=1o9w1STYpixHLh0CiUJXsAu5cCtTaqqKg"><img src="https://drive.google.com/uc?export=view&id=1o9w1STYpixHLh0CiUJXsAu5cCtTaqqKg" align="center" width="200px" height="200px" title="Click to enlarge picture" /> |
