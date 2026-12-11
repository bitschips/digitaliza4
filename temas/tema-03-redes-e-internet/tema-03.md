# Tema 3. Redes e Internet

**Materia:** Digitalización  
**Estado:** Publicado

[Volver al índice general](../../README.md)

## Materiales del tema

- **[Presentación HTML — abrir en el navegador](https://htmlpreview.github.io/?https://github.com/bitschips/digitaliza4/blob/main/temas/tema-03-redes-e-internet/presentaciones/tema-03.html)**
- **[Presentación PPTX — descargar](presentaciones/tema-03-redes-e-internet.pptx)**
- **[Presentación NotebookLM](https://notebooklm.link.google/tPUbgVMdfSu7)**

## Objetivos de aprendizaje

- Reconocer los elementos de una red y distinguir Internet de la Web.
- Identificar dispositivos conectados de una vivienda y comprender el Internet de las Cosas (IoT).
- Interpretar direcciones IP y MAC y comprender los protocolos básicos.
- Identificar las conexiones de un ordenador y realizar comprobaciones sencillas.
- Comprender la velocidad, la latencia y las medidas básicas de seguridad.

## 1. Qué es una red informática

Una red informática es un conjunto de dispositivos conectados que intercambian información siguiendo reglas comunes. Permite compartir archivos, impresoras, aplicaciones y acceso a Internet. Un teléfono, un ordenador y una televisión conectados al router doméstico forman parte de una red local.

Los datos digitales suelen dividirse en paquetes que contienen información de control y datos. Los equipos receptores procesan esos paquetes para reconstruir la información cuando corresponde.

![Una red local](img/red-local.svg)

<!-- IMAGEN: img/red-local.svg | TITULO: Una red local | POSICION: DESPUES -->

## 2. Tipos de redes

| Tipo | Alcance habitual | Ejemplo |
|---|---|---|
| PAN | Entorno personal | Móvil y auriculares Bluetooth |
| LAN | Vivienda, aula o edificio | Ordenadores de un aula |
| WLAN | Red local inalámbrica | Wi-Fi doméstico |
| MAN | Área metropolitana | Red que conecta edificios de una ciudad |
| WAN | Grandes distancias | Red entre sedes de distintos países |

Internet es una red mundial de redes interconectadas. Una LAN puede funcionar sin acceso a Internet.

### 2.1. La red doméstica y el Internet de las Cosas (IoT)

Una red local doméstica no está formada únicamente por ordenadores y móviles. También conecta impresoras Wi-Fi y numerosos objetos inteligentes que intercambian información.

**IoT (Internet of Things, Internet de las Cosas)** es el conjunto de objetos físicos conectados que pueden recoger datos, comunicarlos, recibir órdenes o actuar de forma automática.

| Dispositivo | Función |
|---|---|
| Sensor de temperatura | Mide la temperatura de una habitación |
| Sensor de puerta o ventana | Detecta si se abre o se cierra |
| Cámara y alarma | Vigilan y avisan de incidencias |
| Altavoz inteligente | Recibe órdenes de voz y reproduce sonido |
| Bombilla y enchufe inteligente | Permiten controlar luces y aparatos |
| Termostato inteligente | Regula la calefacción |
| Robot aspirador | Permite programar la limpieza |
| Smart TV e impresora Wi-Fi | Comparten contenidos o servicios en la red |

Los sensores recogen información y los actuadores realizan acciones. Por ejemplo, un sensor detecta que una habitación está fría y un controlador ordena al sistema de calefacción que se encienda.

Muchos dispositivos utilizan Wi-Fi; otros emplean Bluetooth, Zigbee o Thread y pueden comunicarse mediante una pasarela o concentrador conectado a la red doméstica. No todos necesitan conectarse directamente a Internet: algunas automatizaciones funcionan localmente, mientras que otras dependen de servicios en la nube.

**Ejemplo de automatización:** sensor de puerta → controlador → aviso al móvil. Otro ejemplo: sensor de temperatura → controlador → termostato.

![Red doméstica con router, sensores, cámara, altavoz, impresora, bombilla, televisor, robot aspirador, móvil y portátil](img/red-domestica-iot.svg)

<!-- IMAGEN: img/red-domestica-iot.svg | TITULO: Una casa conectada: red doméstica e IoT | POSICION: DESPUES -->

Los dispositivos conectados pueden mejorar la comodidad, la seguridad y la eficiencia energética, pero también plantean riesgos de privacidad. Conviene mantenerlos actualizados, cambiar las contraseñas predeterminadas, revisar sus permisos y, si el router lo permite, separarlos en una red específica para IoT.

### 2.2. Radiaciones electromagnéticas y uso prudente de dispositivos

Los móviles, las tabletas y los ordenadores emiten ondas de radio cuando transmiten mediante Wi-Fi, Bluetooth o redes móviles. El router también transmite. La emisión depende de las conexiones activas y del tráfico; no todos los dispositivos emiten siempre con la misma potencia.

#### Qué es la radiación electromagnética

Es energía que se propaga mediante campos eléctricos y magnéticos. Incluye ondas de radio, luz visible y rayos X, entre otras radiaciones. La **frecuencia**, medida en hercios (Hz), indica las oscilaciones por segundo.

Wi-Fi, Bluetooth y telefonía móvil utilizan **radiación no ionizante**: sus fotones no tienen energía suficiente para ionizar átomos. Los rayos X son ionizantes. La frecuencia y la potencia son magnitudes diferentes: más GHz no significa automáticamente más potencia ni más peligro.

A intensidades suficientemente elevadas, las radiofrecuencias pueden calentar los tejidos. Los límites de exposición buscan proteger frente a efectos adversos establecidos. Las fuentes sanitarias consultadas no han demostrado una relación causal entre efectos adversos y el uso de tecnologías inalámbricas dentro de los límites establecidos; la investigación continúa. **Emitir radiación no implica por sí solo causar daño.**

#### Móviles y cáncer: dos noticias en su contexto

Las noticias científicas deben leerse teniendo en cuenta su fecha, el tipo de estudio y los límites de sus conclusiones.

| Fecha y fuente | Qué comunicó | Cómo interpretarlo |
|---|---|---|
| **31/05/2011 — IARC, agencia de investigación del cáncer de la OMS** | Clasificó los campos electromagnéticos de radiofrecuencia como **posiblemente cancerígenos para los humanos (grupo 2B)**, con evidencia limitada sobre gliomas y neurinomas del acústico entre usuarios de teléfonos inalámbricos. | Existía una sospecha que justificaba seguir investigando. La clasificación no demostraba que usar el móvil causara cáncer ni cuantificaba el riesgo de un usuario. |
| **11/03/2024 — IARC: estudio COSMOS** | En una cohorte de más de **250.000 personas**, con una mediana de seguimiento superior a siete años, quienes acumulaban más horas de llamadas no presentaron mayor riesgo de los tumores estudiados: glioma, meningioma y neurinoma del acústico. | Los resultados no apoyaron una asociación entre el uso del móvil y esos tumores en las condiciones estudiadas. Un estudio por sí solo no demuestra un riesgo cero ni cambia automáticamente una clasificación de la IARC. |

**Lecturas y fuentes originales:**

- [Noticia de RTVE de 2011: clasificación de los móviles como posiblemente cancerígenos](https://www.rtve.es/noticias/20110531/oms-advierte-uso-moviles-posiblemente-cancerigeno-para-hombre/436020.shtml).
- [Comunicado original IARC/OMS del 31/05/2011 (PDF, en inglés)](https://www.iarc.who.int/wp-content/uploads/2018/07/pr208_E.pdf).
- [Noticia de la IARC del 11/03/2024: resultados del estudio COSMOS (en inglés)](https://www.iarc.who.int/news-events/mobile-phone-use-and-brain-tumour-risk-cosmos-a-prospective-cohort-study/).
- [Artículo científico COSMOS publicado en 2024](https://doi.org/10.1016/j.envint.2024.108552).

**Idea clave:** «posiblemente cancerígeno» expresa el grado de evidencia de un posible peligro; no es una probabilidad de desarrollar cáncer. Para valorar una noticia, hay que contrastar su titular con la fuente original y con los estudios posteriores.

#### Potencia emitida y exposición

La **potencia de transmisión** es la energía emitida por segundo, en vatios (W) o milivatios (mW): 1 W = 1.000 mW. No es lo mismo que el consumo eléctrico del aparato.

La exposición depende de la potencia, la distancia, el tiempo de transmisión y las condiciones de uso. Un móvil puede aumentar su potencia cuando tiene mala cobertura. Alejar el emisor del cuerpo suele reducir la exposición; junto a una antena no debe aplicarse sin más una fórmula simple de distancia.

#### SAR: tasa de absorción específica

La **SAR** (Specific Absorption Rate), o tasa de absorción específica, mide la potencia de radiofrecuencia absorbida por unidad de masa de tejido y se expresa en **W/kg**. Es una tasa, no un porcentaje ni una dosis acumulada.

En el marco europeo, el límite local para cabeza y tronco es **2 W/kg, promediado sobre 10 g de tejido**. No debe confundirse con límites de otras regiones que utilizan condiciones distintas.

El fabricante publica los valores SAR en la documentación del modelo, su web o la información reglamentaria del dispositivo; no tienen por qué estar impresos en su carcasa. Puede haber valores distintos para cabeza, cuerpo y extremidades.

El SAR declarado corresponde a pruebas normalizadas en condiciones de máxima emisión. **No indica la exposición real en todo momento ni permite ordenar por sí solo los móviles de más a menos seguros.** Para comparar modelos hay que revisar la misma región, zona corporal y condiciones de ensayo, incluida la separación de prueba.

#### Precauciones prácticas

- Respetar las instrucciones del fabricante, incluidas las distancias de uso indicadas.
- Para reducir la exposición de la cabeza en llamadas largas, usar altavoz o auriculares con cable y mantener el móvil separado del cuerpo.
- Preferir llamadas con buena cobertura: una conexión deficiente puede aumentar la potencia de transmisión.
- Cuando resulte práctico, utilizar Ethernet en equipos fijos y desactivar las conexiones inalámbricas que no se necesiten.
- Situar el router sin contacto directo con el cuerpo y siguiendo sus instrucciones. No existe una distancia universal que separe un uso seguro de uno peligroso.
- Si se activa el modo avión para desconectar, comprobar Wi-Fi y Bluetooth: pueden permanecer activos o reactivarse.
- Consultar fuentes sanitarias y técnicas fiables antes de comprar productos que prometen bloquear la radiación.

Estas medidas permiten reducir la exposición de forma voluntaria; no significan que el uso habitual de equipos conformes haya demostrado causar daño. La prudencia consiste en comprender las magnitudes y utilizar correctamente los aparatos.

![Diferencias entre potencia emitida y SAR, con medidas para reducir la exposición](img/radiofrecuencias-potencia-sar.svg)

<!-- IMAGEN: img/radiofrecuencias-potencia-sar.svg | TITULO: Radiofrecuencias: potencia, SAR y uso prudente | POSICION: DESPUES -->

**Fuentes de consulta:**
- [OMS: redes móviles y salud](https://www.who.int/news-room/questions-and-answers/item/radiation-5g-mobile-networks-and-health).
- [ICNIRP: telefonía móvil, potencia y absorción](https://www.icnirp.org/en/applications/mobile-%20phones/index.html).
- [Servicio Público Federal de Salud de Bélgica: regulación y SAR](https://www.health.belgium.be/en/professionals/enterprises/environment/mobile-phones-regulations-standards).

## 3. Topologías de red

La topología describe cómo se conectan los equipos.

- Estrella: los equipos se conectan a un dispositivo central, normalmente un switch.
- Bus: los equipos comparten un medio común.
- Anillo: los equipos forman un circuito cerrado.
- Malla: existen múltiples conexiones y rutas alternativas entre nodos.

En una estrella, si falla un cable solo suele perder conexión el equipo conectado por ese cable; si falla el dispositivo central, puede quedar afectada toda la red.

```text
              Ordenador A
                   |
Ordenador B --- SWITCH --- Ordenador C
                   |
                 Router
```

![Topologías de red](img/topologias.svg)

<!-- IMAGEN: img/topologias.svg | TITULO: Topologías de red | POSICION: DESPUES -->

## 4. Dispositivos de red

| Dispositivo | Función |
|---|---|
| Tarjeta de red | Permite conectar un equipo a una red |
| Switch | Conecta dispositivos de una LAN y reenvía tramas según direcciones MAC |
| Router | Interconecta redes y encamina paquetes IP |
| Punto de acceso | Permite conectar dispositivos mediante Wi-Fi a una red |
| Módem | Adapta señales para el medio de acceso del operador |
| ONT | Termina la conexión de fibra óptica en redes de acceso ópticas |

Un router doméstico suele integrar varias funciones: router, switch, punto de acceso y, en ocasiones, ONT o módem.

```text
PC -- Ethernet --+
                  +-- Router -- ONT -- Operador -- Internet
Móvil -- Wi-Fi ---+
```

![Router y switch](img/router-switch.svg)

<!-- IMAGEN: img/router-switch.svg | TITULO: Router y switch | POSICION: DESPUES -->

## 5. Conexiones cableadas e inalámbricas

| Tecnología | Medio | Uso |
|---|---|---|
| Ethernet | Cable de cobre o fibra | Redes locales |
| Fibra óptica | Pulsos de luz | Acceso a Internet y enlaces de gran capacidad |
| Wi-Fi | Ondas de radio | Redes locales inalámbricas |
| Bluetooth | Ondas de radio | Periféricos cercanos |
| 4G/5G | Ondas de radio | Conexión móvil mediante operador |

Una conexión Ethernet suele ofrecer estabilidad; Wi-Fi permite movilidad, pero puede sufrir interferencias y obstáculos. Wi-Fi no es sinónimo de Internet: podemos conectarnos a un punto de acceso que no tenga salida a Internet.

![Ethernet y Wi-Fi](img/cable-wifi.svg)

<!-- IMAGEN: img/cable-wifi.svg | TITULO: Ethernet y Wi-Fi | POSICION: DESPUES -->

## 6. Direcciones IP y MAC

La dirección IP identifica una interfaz en una red IP y permite encaminar paquetes. IPv4 utiliza 32 bits (por ejemplo, 192.168.1.25) e IPv6 utiliza 128 bits (por ejemplo, 2001:db8::25).

Las direcciones IPv4 privadas incluyen rangos como 192.168.0.0/16, 10.0.0.0/8 y 172.16.0.0/12. No se encaminan directamente por Internet. En muchos hogares, el router utiliza NAT para permitir que varios equipos compartan una dirección IPv4 pública.

La máscara o prefijo indica qué parte de la IP identifica la red. Con 192.168.1.25/24, la red es 192.168.1.0/24. La puerta de enlace permite alcanzar otras redes; podría ser 192.168.1.1.

La MAC identifica una interfaz en el enlace local, normalmente mediante 48 bits escritos en hexadecimal, como 02:11:22:33:44:55. Puede cambiarse o aleatorizarse por privacidad. No es una dirección que acompañe al paquete por toda Internet.

## 7. Protocolos de comunicación

Un protocolo establece reglas para que los dispositivos puedan comunicarse.

| Protocolo | Función |
|---|---|
| IP | Direccionamiento y encaminamiento de paquetes |
| TCP | Transporte fiable y ordenado de datos |
| UDP | Transporte de datagramas sin garantizar entrega ni orden |
| HTTP | Intercambio de recursos web |
| HTTPS | HTTP protegido mediante TLS |
| ICMP | Mensajes de control y diagnóstico de IP |

TCP puede retransmitir datos perdidos. UDP tiene menos mecanismos incorporados; algunas aplicaciones implementan sus propios mecanismos de fiabilidad. HTTP/3 utiliza QUIC sobre UDP.

Las aplicaciones suelen utilizar puertos: HTTPS emplea habitualmente el 443 y HTTP el 80. Un puerto lógico no es un conector físico.

## 8. DNS y DHCP

DNS traduce nombres de dominio en información como direcciones IP. Permite usar example.com en lugar de memorizar direcciones numéricas.

DHCP proporciona automáticamente parámetros de red a un equipo, como una dirección IPv4, máscara, puerta de enlace y servidores DNS. En IPv6 también existen mecanismos de autoconfiguración como SLAAC.

DNS no asigna la IP local al ordenador y DHCP no traduce los nombres de las páginas web.

![Cómo funciona DNS](img/dns-ip.svg)

<!-- IMAGEN: img/dns-ip.svg | TITULO: Cómo funciona DNS | POSICION: DESPUES -->

## 9. Qué es Internet y cómo funciona

Internet conecta redes de hogares, centros educativos, empresas y operadores mediante routers y enlaces de comunicación.

Cuando abrimos una página HTTPS, de forma simplificada:

1. El navegador obtiene la dirección del servidor mediante DNS, si no la tiene almacenada.
2. El equipo envía paquetes hacia el destino, a través de su red y, si es necesario, de la puerta de enlace.
3. Los routers encaminan los paquetes entre redes.
4. El navegador establece una comunicación protegida mediante TLS y solicita los recursos web.
5. El servidor responde y el navegador interpreta HTML, CSS, JavaScript e imágenes.

```text
Navegador -> Router -> Red del operador -> Internet -> Servidor
          <-             Respuesta web               <-
```

![El viaje de una petición web](img/viaje-paquetes.svg)

<!-- IMAGEN: img/viaje-paquetes.svg | TITULO: El viaje de una petición web | POSICION: DESPUES -->

## 10. Internet y la Web

Internet es la infraestructura y el conjunto de redes interconectadas. La World Wide Web es uno de los servicios que funcionan sobre Internet. El correo electrónico, las llamadas por Internet y otros servicios pueden utilizar protocolos distintos de HTTP.

Una URL como https://example.com/cursos contiene un esquema (https), un nombre de dominio (example.com) y una ruta (/cursos).

Un navegador interpreta recursos web; un buscador ayuda a encontrar información. No son lo mismo.

## 11. Velocidad, ancho de banda y latencia

- Ancho de banda: capacidad de transmisión de un enlace, expresada normalmente en bit/s.
- Rendimiento efectivo: cantidad de datos realmente transferida por unidad de tiempo.
- Latencia: tiempo que tarda la información en desplazarse; ping mide el tiempo de ida y vuelta aproximado.
- Pérdida de paquetes: proporción de paquetes que no llegan a su destino.

Un byte contiene 8 bits. Una conexión de 100 Mbit/s equivale a un máximo teórico de 12,5 MB/s. Descargar 100 MB requeriría al menos unos 8 segundos a ese ritmo, sin contar sobrecargas ni otras limitaciones.

Una conexión rápida puede tener una latencia elevada. En videollamadas y juegos interactivos importan tanto el retardo como la estabilidad.

## 12. Seguridad básica en redes

- Utilizar WPA2 o WPA3 según los dispositivos disponibles y contraseñas robustas.
- Cambiar las credenciales de administración predeterminadas del router y mantenerlo actualizado.
- Utilizar HTTPS, sin confundir el cifrado con una garantía de que una web sea legítima.
- Evitar compartir datos sensibles en redes desconocidas y comprobar los nombres de dominio.
- Mantener el sistema actualizado y el cortafuegos activo.
- Realizar diagnósticos únicamente en equipos y redes autorizados.

![Seguridad en redes](img/seguridad-red.svg)

<!-- IMAGEN: img/seguridad-red.svg | TITULO: Seguridad en redes | POSICION: DESPUES -->

## 13. Actividades propuestas

**[Abrir el índice de actividades del tema](actividades/README.md)**

## 14. Preguntas de repaso

1. ¿Puede una LAN funcionar sin Internet?
2. ¿En qué se diferencian router y switch?
3. ¿Qué diferencia hay entre Wi-Fi e Internet?
4. ¿Qué función tiene una dirección IP? ¿Y una MAC?
5. ¿Para qué sirven DNS y DHCP?
6. ¿Qué diferencia existe entre TCP y UDP?
7. ¿Qué significa HTTPS?
8. ¿Qué ocurre al abrir una página web?
9. ¿Cuántos MB/s teóricos equivalen a 200 Mbit/s?
10. ¿Por qué una conexión con gran ancho de banda puede resultar lenta en un videojuego?

11. ¿Qué significa IoT? Enumera cinco dispositivos de una casa conectada y describe una automatización.

12. ¿Qué diferencia hay entre potencia emitida y SAR? ¿Por qué un SAR máximo menor no garantiza menor exposición en cualquier situación?

## 15. Glosario

| Término | Significado |
|---|---|
| SAR | Tasa de absorción específica, medida en W/kg |
| Radiofrecuencia | Parte del espectro electromagnético utilizada en comunicaciones inalámbricas |
| IoT | Internet de las Cosas: objetos conectados que intercambian información |
| LAN | Red de área local |
| WAN | Red de área extensa |
| IP | Protocolo de Internet y, según contexto, dirección asociada |
| MAC | Dirección de control de acceso al medio |
| DNS | Sistema de nombres de dominio |
| DHCP | Protocolo de configuración dinámica |
| NAT | Traducción de direcciones de red |
| TLS | Protocolo de protección criptográfica de comunicaciones |
| Latencia | Retardo de comunicación |
| Paquete | Unidad de información transmitida a nivel de red |

---

<!-- PRESENTACION:EXCLUIR -->

## 16. Ideas opcionales para desarrollar más adelante

**Referencia docente:** propuestas relacionadas con el apartado 2.2 sobre radiaciones y comunicaciones inalámbricas. Esta lista queda fuera de las presentaciones HTML y PPTX; se conserva para futuras ampliaciones.

1. **Cómo viaja la información por ondas.** Comparar radio, Wi-Fi, Bluetooth y telefonía móvil: qué tienen en común y qué cambia entre sus usos y formas de transmitir información.
2. **Radiación ionizante y no ionizante.** Ampliar la comparación entre ondas de radio y rayos X, con un esquema del espectro electromagnético y sus diferencias.
3. **Verificación de noticias sobre salud y tecnología.** Trabajar la diferencia entre sospecha, asociación estadística y causalidad; contrastar titulares con fuentes originales y estudios posteriores, tomando como referencia las noticias del apartado 2.2.
4. **Privacidad y geolocalización.** Investigar cómo se estima la ubicación mediante GPS, redes Wi-Fi y antenas móviles, y revisar los permisos de ubicación de las aplicaciones.
5. **Práctica de cobertura Wi-Fi.** Comparar la señal a distintas distancias y con paredes de por medio, registrando observaciones. Distinguir cobertura y exposición: las barras de señal no miden el riesgo para la salud.

**Prioridad sugerida:** comenzar por la práctica de cobertura y la verificación de noticias. Son ideas pendientes, no actividades desarrolladas ni contenidos incorporados a las diapositivas.

<!-- PRESENTACION:FIN_EXCLUSION -->

## Control de versiones

- **Versión del contenido:** 1.5.0
- **Última actualización:** 11/12/2026
- **Estado:** Publicado
