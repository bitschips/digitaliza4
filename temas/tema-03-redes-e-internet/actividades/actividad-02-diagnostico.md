# Actividad 2. Explora la configuración de red

[Volver al índice](README.md)

**Duración:** 35 minutos. Usa solo equipos y redes autorizados. No modifiques configuraciones ni publiques direcciones reales.

| Tarea | Linux | Windows | macOS |
|---|---|---|---|
| Ver interfaces | ip addr | ipconfig /all | ifconfig |
| Ver rutas | ip route | route print | netstat -rn |
| Comprobar destino | ping -c 4 example.com | ping -n 4 example.com | ping -c 4 example.com |
| Consultar DNS | nslookup example.com | nslookup example.com | nslookup example.com |

1. Identifica una interfaz activa, su IP y la puerta de enlace.
2. Ejecuta ping hacia la puerta de enlace si está permitido y después hacia example.com.
3. Registra el tiempo medio y pérdida de paquetes, si hay respuesta.
4. Consulta DNS y compara los resultados.
5. Explica por qué la ausencia de respuesta a ping no demuestra por sí sola que un servidor esté apagado (ICMP puede estar filtrado).

Si una utilidad no está instalada o está bloqueada, anótalo sin intentar eludir restricciones.

**Entrega:** tabla de resultados anonimizada y conclusiones. **Criterios:** identificación (3), pruebas (3), interpretación (4).
