---
id: 22
title: 'ADSB Radar (Radar casero) [EN CONSTRUCCIÓN]'
date: 2014-03-24T21:49:21+00:00
author: aletsh
layout: post
guid: http://alejandroguerrero.es/2014/03/24/adsb-radar-radar-casero-en-construccion/
permalink: /adsb-radar-radar-casero-en-construccion/
categories:
  - Hardware
tags:
  - hardware
  - radio
  - raspberry-pi
---
Unas breves lineas para dar a conocer como hacer un Radar de bajo coste y poder ver las aeronaves y mas cosas que ahora no vienen al caso y no se si puedo publicar en vuestro ordenador.

## Materiales: {#materiales}

  * 1 ADSB Antena (Yo tengo una Antena TDT Usb que puede recibir a 1090 MHz)
  * Un cable USB de 30m (si no lo teneis y quereis construirlo vosotros mismo necesitareis Cable de red)
  * Caja estanca + soporte mastil
  * Soldador
  * Cable USB Macho – Hembra
  * …

## Construcción {#construccin}

### Cable de red (Si tenéis cable USB pasad al siguiente punto) {#cablederedsiteniscableusbpasadalsiguientepunto}

La construcción en si es muy sencilla lo que a lo mejor se os puede complicar un poco. Pero para ello os mando a otra vez para que veáis el proceso de soldadura para obtener así un cable de red hasta 30 metros (mas he leído que pierde señal) .

Ahora toca elegir lugar donde poner el USB con la antena.

Url para construiros el cable USB con cable UTP: <http://www.instructables.com/id/How-to-Extend-yout-USB-using-UTP/?lang=es>

Url de la busqueda en Google para fabricar el cable usb: <https://www.google.es/search?q=make+usb+with+utp&oq=make+usb+with+utp&aqs=chrome..69i57.7631j0j7&sourceid=chrome&es_sm=0&ie=UTF-8>

## Recibir información {#recibirinformacin}

Para recibir la información necesitamos tener como no, el USB enchufado a nuestro equipo.

Deberemos cambiarle los drivers con este programa: [Zadig](http://zadig.akeo.ie/) y seguir los pasos que os pone en la Web.

Una vez tengáis los drivers cambiados ya podemos obtener información.

Para recibir información necesitáis tener estos dos programas:

  * RTL1090 (que aparece en la foto)
  * adsbSCOPE (que aparece en la foto)<figure class="wp-caption aligncenter" id="attachment_607" style="max-width: 1024px">\[![ADSB RADAR SCREEN 1\](/content/images/2014/03/adsb-radar-screen-1.jpg)](/content/images/2014/03/adsb-radar-screen-1.jpg)<figcaption class="wp-caption-text">ADSB RADAR SCREEN – ADSB SCOPE – Aviones a tiempo real</figcaption></figure> <figure class="wp-caption aligncenter" id="attachment_608" style="max-width: 499px">\[![ADSB RADAR SCREEN 2\](/content/images/2014/03/adsb-radar-screen-2.jpg)](/content/images/2014/03/adsb-radar-screen-2.jpg)<figcaption class="wp-caption-text">ADSB RADAR SCREEN – T-LEPA8 es mi alias en Flight Radar 24</figcaption></figure> 

\## Más adelante escribiré sobre:

  * Mostrar aviones en un mapa.
  * Recibir audio desde frecuencia aérea.

> No me hago responsable de los daños que puedan ocasionar a terceros a partir de este post. Este post es solo informativo y para publicar los pasos que he seguido para poder publicar los datos que recibo a la web www.flightradar24.com</p>