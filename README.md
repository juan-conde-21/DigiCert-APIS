# Manual de casos de prueba API DigiCert CertCentral para IBM Concert

---

## 1. Objetivo del manual

Este manual describe los casos de prueba necesarios para validar la integración entre IBM Concert y DigiCert CertCentral, considerando un alcance inicial seguro y controlado.

El objetivo es que cualquier responsable técnico pueda ejecutar las pruebas de forma ordenada, entender qué hace cada API, qué información se obtiene, qué evidencia debe generarse y qué permisos mínimos se requieren.

El alcance recomendado para la primera etapa se basa en operaciones de solo lectura. No se consideran acciones de emisión, reemisión, revocación, modificación o eliminación de certificados dentro de DigiCert.

---

## 2. Alcance del manual

Este manual cubre las siguientes actividades:

- Validar conectividad hacia DigiCert CertCentral.
- Validar que la API Key funcione correctamente.
- Validar permisos de consulta sobre órdenes y certificados.
- Listar certificados activos emitidos.
- Consultar el detalle de una orden de certificado.
- Identificar certificados próximos a vencer.
- Generar un reporte exportable de órdenes/certificados.
- Descargar certificados activos.
- Descargar certificados en formato específico.
- Consultar la cadena de certificados.
- Listar certificados intermedios disponibles.
- Definir el alcance mínimo de permisos requeridos.
- Separar claramente los casos dentro y fuera del alcance inicial.

---

## 3. Enfoque recomendado

Para la primera validación se recomienda trabajar con una API Key temporal con permisos de solo lectura.

Este enfoque permite demostrar el valor del flujo sin generar cambios sobre DigiCert ni sobre los certificados administrados por la organización.

El flujo inicial debe permitir:

1. Consultar certificados desde DigiCert CertCentral.
2. Obtener información de vigencia y metadata técnica.
3. Identificar certificados próximos a vencer.
4. Cruzar la información con un inventario interno.
5. Clasificar certificados por criticidad.
6. Descargar el certificado activo cuando corresponda.
7. Consultar la cadena de certificados.
8. Generar una salida consolidada para notificación o seguimiento.

---

## 4. Premisas técnicas

Antes de ejecutar los casos de prueba, se deben validar las siguientes premisas:

- La organización cuenta con una instancia de DigiCert CertCentral.
- La instancia expone la API de DigiCert CertCentral Services API.
- Se cuenta con una API Key válida.
- La API Key se enviará mediante el header `X-DC-DEVKEY`.
- Las llamadas se ejecutarán por HTTPS sobre el puerto 443.
- El servidor de ejecución o Remote Worker tiene salida hacia DigiCert.
- La API Key tiene permisos de solo lectura para la primera etapa.
- El inventario interno estará disponible como archivo, export, SharePoint, repositorio compartido u otra fuente definida.
- Las pruebas de instalación o renovación de certificados solo se ejecutarán en servidores no productivos o servicios clonados.

---

## 5. Base URL de DigiCert

Se debe confirmar cuál es la instancia utilizada antes de ejecutar las pruebas.

### 5.1 CertCentral US

```text
https://www.digicert.com/services/v2
```

### 5.2 CertCentral Europe

```text
https://certcentral.digicert.eu/services/v2
```

### 5.3 Variable sugerida

Para facilitar las pruebas, se recomienda definir la URL base como variable de entorno.

```bash
export DC_BASE_URL="https://www.digicert.com/services/v2"
```

Para CertCentral Europe:

```bash
export DC_BASE_URL="https://certcentral.digicert.eu/services/v2"
```

---

## 6. Autenticación

La autenticación se realiza mediante una API Key enviada en el header `X-DC-DEVKEY`.

### 6.1 Variable sugerida

```bash
export DC_API_KEY="<API_KEY>"
```

### 6.2 Header requerido

```bash
-H "X-DC-DEVKEY: ${DC_API_KEY}"
```

### 6.3 Consideraciones de seguridad

La API Key debe tratarse como secreto. Para la ejecución del flujo se recomienda:

- Usar una API Key temporal.
- Asociarla preferentemente a un usuario de servicio.
- Configurar permisos de solo lectura.
- Restringir el alcance a la división, container o grupo necesario, si aplica.
- Evitar el uso de usuarios nominales cuando sea posible.
- No registrar la API Key en logs.
- No colocar la API Key en scripts versionados.
- No compartir capturas donde se visualice la API Key.
- Revocar o rotar la API Key al finalizar la prueba, si no continuará en uso.

---

## 7. Permisos mínimos requeridos

Para la primera etapa se recomienda solicitar una API Key con restricción `View Only` o equivalente.

El objetivo es permitir únicamente operaciones `GET`, evitando acciones que modifiquen información o cambien el ciclo de vida de los certificados.

### 7.1 Permisos necesarios para la primera etapa

| Necesidad | Permiso requerido | Motivo |
|---|---|---|
| Validar autorización | Visualización de permisos / `view_orders` | Confirmar que la API Key puede consultar órdenes. |
| Listar certificados | Lectura sobre órdenes y certificados | Construir el inventario base desde DigiCert. |
| Consultar detalle | Lectura sobre órdenes | Obtener metadata completa de cada certificado. |
| Descargar certificado activo | Lectura sobre certificados | Obtener el certificado vigente como evidencia o insumo técnico. |
| Consultar cadena | Lectura sobre certificados | Obtener intermedios o cadena de confianza. |
| Consultar reportes | Lectura sobre reportes | Obtener resumen o export de vencimientos. |

### 7.2 Permisos no requeridos en la primera etapa

| Acción | Método típico | Estado recomendado | Motivo |
|---|---|---|---|
| Emitir certificado | `POST` | Fuera de alcance | Puede generar costos, aprobaciones o cambios reales. |
| Reemitir certificado | `POST` | Fuera de alcance | Modifica el ciclo de vida del certificado. |
| Revocar certificado | `PUT` | Fuera de alcance | Acción de alto impacto operativo. |
| Modificar orden | `PUT` | Fuera de alcance | No es necesario para inventario ni descarga. |
| Eliminar registros | `DELETE` | Fuera de alcance | No corresponde a la validación. |
| Administrar usuarios | `POST` / `PUT` / `DELETE` | Fuera de alcance | No forma parte del flujo de certificados. |
| Cambiar validaciones de dominio | `POST` / `PUT` | Fuera de alcance | No aplica al caso inicial. |

---

## 8. Variables sugeridas para ejecución

Antes de iniciar las pruebas, se recomienda definir las siguientes variables:

```bash
export DC_BASE_URL="https://www.digicert.com/services/v2"
export DC_API_KEY="<API_KEY>"
export ORDER_ID="<ORDER_ID>"
export CERTIFICATE_ID="<CERTIFICATE_ID>"
export FORMAT_TYPE="<FORMAT_TYPE>"
```

Estas variables deben reemplazarse con los valores reales obtenidos durante la ejecución.

---

# 9. Casos de prueba

---

## CP-01 - Validar conectividad hacia DigiCert CertCentral

### Objetivo

Confirmar que el servidor de ejecución o Remote Worker puede conectarse hacia la API de DigiCert por HTTPS.

### API involucrada

No corresponde a una API funcional de negocio. Es una prueba de conectividad hacia la URL base.

### Precondiciones

- El servidor de ejecución debe tener salida a internet o salida controlada por proxy.
- Debe estar definida la variable `DC_BASE_URL`.
- Debe estar permitido el tráfico HTTPS por el puerto 443.

### Procedimiento

Ejecutar:

```bash
curl -I "${DC_BASE_URL}"
```

### Resultado esperado

Se debe recibir una respuesta HTTP desde DigiCert.

El objetivo de este caso no es validar credenciales, sino confirmar conectividad, resolución DNS y salida por red.

### Evidencia requerida

- Salida del comando `curl -I`.
- Código HTTP recibido.
- Fecha y hora de ejecución.
- Servidor desde donde se ejecutó la prueba.

### Permisos requeridos

No requiere permisos de DigiCert.

### Posibles errores

| Error | Posible causa | Acción sugerida |
|---|---|---|
| No resuelve DNS | Problema de resolución de nombres | Validar DNS corporativo. |
| Timeout | Bloqueo de firewall, proxy o salida a internet | Validar reglas de red. |
| 403 / 404 | La URL responde, pero no acepta la ruta base | Continuar con prueba funcional usando endpoint válido. |
| Error de certificado TLS | Inspección SSL o CA corporativa | Validar configuración de certificados del proxy. |

---

## CP-02 - Validar API Key y permiso de consulta de órdenes

### Objetivo

Validar que la API Key funciona y que el usuario o usuario de servicio asociado tiene permisos para visualizar órdenes/certificados.

### API involucrada

```http
GET /authorization/view_orders
```

### Precondiciones

- Debe existir conectividad validada hacia DigiCert.
- Debe existir una API Key válida.
- La API Key debe estar definida en la variable `DC_API_KEY`.
- El usuario asociado a la API Key debe tener permisos para visualizar órdenes.

### Procedimiento

Ejecutar:

```bash
curl -X GET \
  "${DC_BASE_URL}/authorization/view_orders" \
  -H "Content-Type: application/json" \
  -H "X-DC-DEVKEY: ${DC_API_KEY}"
```

### Qué hace esta API

Esta API valida si la identidad autenticada puede ejecutar una acción específica dentro de DigiCert CertCentral.

En este caso se valida la acción `view_orders`, necesaria para consultar órdenes y certificados.

### Resultado esperado

Se espera una respuesta que confirme autorización.

Ejemplo referencial:

```json
{
  "authorized": true,
  "permission": "view_orders"
}
```

### Evidencia requerida

- Comando ejecutado sin exponer la API Key.
- Código HTTP recibido.
- Respuesta de autorización.
- Confirmación de que `authorized` retorna `true` o equivalente.

### Permisos requeridos

- API Key válida.
- Permiso de visualización de órdenes.
- Restricción recomendada: `View Only`.

### Criterio de éxito

El permiso debe aparecer autorizado.

Si la respuesta indica que no está autorizado, no se debe continuar con los siguientes casos hasta corregir los permisos.

### Posibles errores

| Error | Posible causa | Acción sugerida |
|---|---|---|
| 401 Unauthorized | API Key inválida, revocada o mal enviada | Validar API Key y header `X-DC-DEVKEY`. |
| 403 Forbidden | API Key válida, pero sin permisos suficientes | Ajustar permisos del usuario o usuario de servicio. |
| `authorized: false` | No tiene permiso `view_orders` | Solicitar permiso de visualización de órdenes. |

---

## CP-03 - Listar órdenes/certificados activos emitidos

### Objetivo

Obtener el inventario base de certificados desde DigiCert CertCentral.

### API involucrada

```http
GET /order/certificate
```

### Precondiciones

- API Key validada.
- Permiso de visualización de órdenes confirmado.
- Se debe haber ejecutado correctamente el CP-02.

### Procedimiento

Ejecutar:

```bash
curl -X GET \
  "${DC_BASE_URL}/order/certificate?filters[status]=active_issued&limit=5000" \
  -H "Content-Type: application/json" \
  -H "X-DC-DEVKEY: ${DC_API_KEY}" \
  -o digicert_certificados_activos.json
```

### Qué hace esta API

Esta API lista las órdenes de certificados visibles para la identidad autenticada.

Para este caso se filtra por certificados activos emitidos mediante:

```text
filters[status]=active_issued
```

Esto permite evitar órdenes canceladas, revocadas, pendientes o que no correspondan al análisis inicial.

### Para qué sirve dentro del flujo

Este endpoint permite construir el inventario inicial desde DigiCert.

Con la información obtenida se puede identificar:

- `order_id`.
- Nombre común o `common_name`.
- SANs o nombres alternativos.
- Estado de la orden/certificado.
- Fechas de vigencia.
- Días restantes para vencimiento, si el campo está disponible.
- Producto del certificado.
- Organización.
- Container o división, si aplica.
- Identificador de certificado, si está incluido en la respuesta.

### Resultado esperado

Se debe generar un archivo JSON con el listado de órdenes/certificados activos visibles para la API Key.

### Evidencia requerida

- Archivo `digicert_certificados_activos.json`.
- Total de registros obtenidos.
- Confirmación de al menos un `order_id` válido para pruebas posteriores.
- Confirmación de si la respuesta incluye fechas de vencimiento.

### Permisos requeridos

- Lectura sobre órdenes.
- Lectura sobre certificados.
- Restricción recomendada: `View Only`.

### Criterio de éxito

La API debe retornar certificados activos emitidos y debe permitir seleccionar al menos un `order_id` para continuar con los siguientes casos.

### Observaciones

Si el listado no contiene todos los campos necesarios, se debe continuar con el CP-04 para consultar el detalle de cada orden.

---

## CP-04 - Consultar detalle de una orden de certificado

### Objetivo

Consultar el detalle de una orden específica para obtener metadata completa del certificado.

### API involucrada

```http
GET /order/certificate/{order_id}
```

### Precondiciones

- Debe existir un `order_id` válido obtenido desde CP-03.
- La variable `ORDER_ID` debe estar definida.

### Procedimiento

Definir el `order_id`:

```bash
export ORDER_ID="<ORDER_ID>"
```

Ejecutar:

```bash
curl -X GET \
  "${DC_BASE_URL}/order/certificate/${ORDER_ID}" \
  -H "Content-Type: application/json" \
  -H "X-DC-DEVKEY: ${DC_API_KEY}" \
  -o digicert_detalle_orden_${ORDER_ID}.json
```

### Qué hace esta API

Esta API devuelve el detalle de una orden de certificado.

Se utiliza cuando ya se conoce el `order_id` y se necesita información más completa que la entregada por el listado general.

### Para qué sirve dentro del flujo

Este endpoint permite enriquecer el inventario con campos útiles para correlación y automatización.

Campos que se deben revisar:

- `id` u `order_id`.
- `certificate.id`.
- `certificate.common_name`.
- `certificate.dns_names`.
- `certificate.csr`.
- `certificate.server_platform`.
- `status`.
- `organization`.
- `container`.
- `valid_from`.
- `valid_till`.
- `signature_hash`.
- `product_name`.
- `user_assignments`.
- `custom_fields`.
- `serial_number`, si está disponible.
- `thumbprint`, si está disponible.

### Resultado esperado

Se debe generar un archivo JSON con el detalle de la orden y el objeto `certificate`.

### Evidencia requerida

- Archivo `digicert_detalle_orden_<ORDER_ID>.json`.
- Identificación del `certificate_id`.
- Confirmación de fecha de vigencia.
- Confirmación de campos útiles para cruce con inventario interno.

### Permisos requeridos

- Lectura sobre órdenes.
- Lectura sobre certificados.
- Restricción recomendada: `View Only`.

### Criterio de éxito

La respuesta debe permitir identificar el certificado asociado a la orden y sus datos de vigencia.

### Observaciones

Este caso ayuda a definir con qué campo se realizará el cruce contra el inventario interno:

- `common_name`.
- `dns_names`.
- `order_id`.
- `certificate_id`.
- `serial_number`.
- `thumbprint`.

---

## CP-05 - Obtener resumen de certificados próximos a vencer

### Objetivo

Obtener un resumen ejecutivo de órdenes y certificados próximos a vencer.

### API involucrada

```http
GET /report/order/expiring?include_expiring_certs=true
```

### Precondiciones

- API Key válida.
- Permisos de lectura sobre reportes.
- Visibilidad sobre las órdenes/certificados que se desean analizar.

### Procedimiento

Ejecutar:

```bash
curl -X GET \
  "${DC_BASE_URL}/report/order/expiring?include_expiring_certs=true" \
  -H "Content-Type: application/json" \
  -H "X-DC-DEVKEY: ${DC_API_KEY}" \
  -o digicert_resumen_vencimientos.json
```

### Qué hace esta API

Esta API devuelve conteos de órdenes y certificados próximos a vencer en ventanas de tiempo predefinidas.

Normalmente permite visualizar rangos como:

- 0 a 30 días.
- 30 a 60 días.
- 60 a 90 días.
- Certificados vencidos recientemente.

### Para qué sirve dentro del flujo

Este endpoint es útil para mostrar un indicador rápido de exposición por vencimiento.

Puede utilizarse para:

- Generar un resumen ejecutivo.
- Activar un flujo si existen certificados en ventana crítica.
- Complementar el inventario detallado.
- Validar si la organización tiene certificados vencidos o próximos a vencer.

### Resultado esperado

Se debe generar un archivo JSON con conteos por ventana de vencimiento.

### Evidencia requerida

- Archivo `digicert_resumen_vencimientos.json`.
- Conteo de certificados por ventana de vencimiento.
- Identificación de rangos con mayor riesgo.

### Permisos requeridos

- Lectura sobre reportes.
- Visibilidad sobre órdenes/certificados.
- Restricción recomendada: `View Only`.

### Criterio de éxito

La API debe retornar conteos de vencimiento.

### Observaciones

Este endpoint no reemplaza el inventario detallado. Para un flujo operativo se recomienda usar CP-03 y CP-04.

---

## CP-06 - Generar reporte CSV de órdenes/certificados

### Objetivo

Obtener un reporte exportable en formato CSV con información de órdenes/certificados.

### API involucrada

```http
GET /report/order
```

### Precondiciones

- API Key válida.
- Permisos de lectura sobre reportes.
- Visibilidad sobre las órdenes/certificados.

### Procedimiento

Ejecutar:

```bash
curl -X GET \
  "${DC_BASE_URL}/report/order?limit=5000" \
  -H "X-DC-DEVKEY: ${DC_API_KEY}" \
  -o digicert_order_report.csv
```

### Qué hace esta API

Esta API genera un reporte CSV de órdenes de certificados.

Es útil cuando se requiere revisar información en formato tabular o cargar datos como entrada inicial para un workflow.

### Para qué sirve dentro del flujo

Este endpoint puede utilizarse como alternativa cuando se requiere avanzar rápidamente con un archivo exportable.

Permite:

- Revisar columnas disponibles.
- Cargar información en un inventario inicial.
- Cruzar datos con SharePoint, Excel o file server.
- Validar reglas de criticidad.
- Generar evidencia de certificados administrados.

### Resultado esperado

Se debe generar el archivo `digicert_order_report.csv`.

Columnas útiles que deben revisarse:

- `order_id`.
- `status`.
- `server_type`.
- `issuing_ca`.
- `common_name`.
- `dns_names`.
- `product_name`.
- `valid_from`.
- `valid_till`.
- `thumbprint`.
- `serial_number`.
- `user_email`.
- `organization_name`.
- `container_name`.

### Evidencia requerida

- Archivo CSV generado.
- Número de registros exportados.
- Columnas disponibles.
- Validación de campos útiles para correlación.

### Permisos requeridos

- Lectura sobre reportes.
- Visibilidad sobre órdenes/certificados.
- Restricción recomendada: `View Only`.

### Criterio de éxito

El archivo CSV debe descargarse correctamente y debe contener información suficiente para cruzarse con el inventario interno.

### Observaciones

Este caso puede funcionar como fallback si la integración directa por JSON no se completa dentro del plazo disponible.

---

## CP-07 - Descargar certificado activo usando Order ID

### Objetivo

Descargar el certificado activo asociado a una orden específica.

### API involucrada

```http
GET /certificate/download/order/{order_id}
```

### Precondiciones

- Debe existir un `order_id` válido.
- La variable `ORDER_ID` debe estar definida.
- La API Key debe tener permisos de lectura sobre certificados.

### Procedimiento

Ejecutar:

```bash
curl -X GET \
  "${DC_BASE_URL}/certificate/download/order/${ORDER_ID}" \
  -H "Content-Type: application/json" \
  -H "X-DC-DEVKEY: ${DC_API_KEY}" \
  -o certificado_descargado_${ORDER_ID}.pem
```

### Qué hace esta API

Esta API descarga el certificado activo actual de una orden.

No debe utilizarse para modificar, renovar, revocar o emitir certificados.

### Para qué sirve dentro del flujo

Este endpoint permite validar que IBM Concert puede obtener el certificado vigente desde DigiCert.

Puede utilizarse para:

- Guardar evidencia técnica de descarga.
- Validar fecha de expiración del certificado descargado.
- Preparar una prueba controlada de instalación.
- Comparar el certificado descargado contra el certificado publicado en un endpoint.

### Resultado esperado

Se debe generar un archivo de certificado.

### Evidencia requerida

- Archivo de certificado descargado.
- Validación de `subject`.
- Validación de `issuer`.
- Validación de fechas.
- Validación de serial o fingerprint.

### Validación local sugerida

```bash
openssl x509 -in certificado_descargado_${ORDER_ID}.pem -noout -subject -issuer -dates -serial -fingerprint -sha256
```

### Permisos requeridos

- Lectura sobre certificados.
- Visualización sobre la orden.
- Restricción recomendada: `View Only`.

### Criterio de éxito

El certificado debe descargarse correctamente y debe poder inspeccionarse con `openssl`.

### Observaciones

Se debe confirmar el formato devuelto por defecto, ya que puede depender de la plataforma configurada en la orden.

---

## CP-08 - Descargar certificado en formato específico

### Objetivo

Descargar el certificado activo en un formato específico según la tecnología destino.

### API involucrada

```http
GET /certificate/download/order/{order_id}/format/{format_type}
```

### Precondiciones

- Debe existir un `order_id` válido.
- La variable `ORDER_ID` debe estar definida.
- La variable `FORMAT_TYPE` debe estar definida.
- Se debe conocer el formato requerido por la tecnología destino.

### Procedimiento

Definir formato:

```bash
export FORMAT_TYPE="<FORMAT_TYPE>"
```

Ejecutar:

```bash
curl -X GET \
  "${DC_BASE_URL}/certificate/download/order/${ORDER_ID}/format/${FORMAT_TYPE}" \
  -H "Content-Type: application/json" \
  -H "X-DC-DEVKEY: ${DC_API_KEY}" \
  -o certificado_${ORDER_ID}_${FORMAT_TYPE}
```

### Qué hace esta API

Esta API descarga el certificado activo de una orden en el formato indicado por `format_type`.

### Para qué sirve dentro del flujo

Este endpoint permite preparar la descarga según la tecnología donde se utilizará el certificado.

Ejemplos de destinos:

- Apache / Linux.
- IIS / Windows.
- NGINX.
- Java Keystore, si aplica.
- Otros servicios que requieran un formato específico.

### Resultado esperado

Se debe generar un archivo de certificado en el formato solicitado.

### Evidencia requerida

- Archivo descargado.
- Formato utilizado.
- Tecnología destino asociada.
- Validación técnica del archivo, si aplica.

### Permisos requeridos

- Lectura sobre certificados.
- Visualización sobre la orden.
- Restricción recomendada: `View Only`.

### Criterio de éxito

El certificado debe descargarse en el formato esperado y debe ser utilizable para la prueba técnica definida.

### Observaciones

Antes de ejecutar este caso se debe confirmar qué valores de `format_type` son válidos para la instancia y producto utilizado.

También se debe confirmar qué formatos se utilizan actualmente para Apache/Linux e IIS/Windows.

---

## CP-09 - Descargar certificado usando Certificate ID

### Objetivo

Descargar un certificado específico usando el identificador del certificado.

### API involucrada

```http
GET /certificate/{certificate_id}/download/platform
```

### Precondiciones

- Debe existir un `certificate_id` válido obtenido desde CP-04.
- La variable `CERTIFICATE_ID` debe estar definida.

### Procedimiento

Definir el `certificate_id`:

```bash
export CERTIFICATE_ID="<CERTIFICATE_ID>"
```

Ejecutar:

```bash
curl -X GET \
  "${DC_BASE_URL}/certificate/${CERTIFICATE_ID}/download/platform" \
  -H "Content-Type: application/json" \
  -H "X-DC-DEVKEY: ${DC_API_KEY}" \
  -o certificado_por_certificate_id_${CERTIFICATE_ID}.pem
```

### Qué hace esta API

Esta API descarga un certificado usando directamente el `certificate_id`.

### Para qué sirve dentro del flujo

Este endpoint se utiliza cuando se requiere trabajar con un certificado específico y no solo con la orden.

Puede ser útil cuando:

- Se necesita evitar ambigüedad entre orden y certificado.
- Se requiere identificar exactamente qué certificado se descargó.
- Se trabaja con información obtenida desde el detalle de orden.

### Resultado esperado

Se debe generar un archivo de certificado asociado al `certificate_id` indicado.

### Evidencia requerida

- Archivo descargado.
- `certificate_id` utilizado.
- Validación con `openssl`.

### Permisos requeridos

- Lectura sobre certificados.
- Restricción recomendada: `View Only`.

### Criterio de éxito

El certificado debe descargarse correctamente y debe poder inspeccionarse.

### Observaciones

Este caso se ejecuta después de CP-04, ya que el `certificate_id` se obtiene desde el detalle de la orden.

---

## CP-10 - Consultar cadena del certificado

### Objetivo

Obtener la cadena de certificados asociada a un certificado emitido.

### API involucrada

```http
GET /certificate/{certificate_id}/chain
```

### Precondiciones

- Debe existir un `certificate_id` válido.
- La variable `CERTIFICATE_ID` debe estar definida.
- La API Key debe tener permisos de lectura sobre certificados.

### Procedimiento

Ejecutar:

```bash
curl -X GET \
  "${DC_BASE_URL}/certificate/${CERTIFICATE_ID}/chain" \
  -H "Content-Type: application/json" \
  -H "X-DC-DEVKEY: ${DC_API_KEY}" \
  -o cadena_certificado_${CERTIFICATE_ID}.json
```

### Qué hace esta API

Esta API devuelve la cadena del certificado emitido, incluyendo certificados intermedios.

### Para qué sirve dentro del flujo

Este endpoint permite obtener los intermedios necesarios para una instalación completa.

Puede utilizarse para:

- Preparar el paquete de instalación.
- Validar que la cadena está disponible.
- Evitar fallas por cadena incompleta.
- Adjuntar intermedios en procesos de Apache, IIS u otras tecnologías.

### Resultado esperado

Se debe generar un archivo JSON con la cadena de certificados.

### Evidencia requerida

- Archivo `cadena_certificado_<CERTIFICATE_ID>.json`.
- Identificación de certificados intermedios.
- Validación de que la cadena corresponde al certificado consultado.

### Permisos requeridos

- Lectura sobre certificados.
- Restricción recomendada: `View Only`.

### Criterio de éxito

La API debe retornar la cadena/intermedios asociados al certificado.

### Observaciones

Este caso es importante si se realizará una prueba de instalación o validación técnica sobre Apache, IIS u otro servicio.

---

## CP-11 - Listar certificados intermedios de la cuenta

### Objetivo

Listar certificados intermedios disponibles en la cuenta de DigiCert.

### API involucrada

```http
GET /certificate/intermediates
```

### Precondiciones

- API Key válida.
- Permisos de lectura sobre certificados.

### Procedimiento

Ejecutar:

```bash
curl -X GET \
  "${DC_BASE_URL}/certificate/intermediates" \
  -H "Content-Type: application/json" \
  -H "X-DC-DEVKEY: ${DC_API_KEY}" \
  -o intermediates.json
```

### Qué hace esta API

Esta API permite consultar certificados intermedios asociados a la cuenta o productos disponibles.

### Para qué sirve dentro del flujo

Este endpoint sirve como apoyo cuando se necesita validar o preparar cadenas de confianza.

Puede utilizarse para:

- Revisar intermedios disponibles.
- Identificar certificados de cadena.
- Complementar una instalación.
- Validar información de confianza.

### Resultado esperado

Se debe generar el archivo `intermediates.json` con el listado de intermedios disponibles.

### Evidencia requerida

- Archivo `intermediates.json`.
- Conteo de intermedios retornados.
- Identificación de intermedios relevantes para el certificado en prueba.

### Permisos requeridos

- Lectura sobre certificados.
- Restricción recomendada: `View Only`.

### Criterio de éxito

La API debe retornar los intermedios disponibles o la información esperada según el alcance de la cuenta.

### Observaciones

Este caso es complementario. Si CP-10 entrega la cadena completa, CP-11 puede quedar como validación adicional.

---

# 10. Casos fuera de alcance inicial

Los siguientes casos no deben ejecutarse en la primera etapa, porque requieren permisos de escritura o pueden generar impacto operativo.

---

## FA-01 - Reemitir certificado

### API referencial

```http
POST /order/certificate/{order_id}/reissue
```

### Motivo de exclusión

La reemisión requiere enviar datos como CSR, nombres, plataforma, SANs y otros parámetros. Esta operación modifica el ciclo de vida del certificado.

### Riesgos

- Generación de cambios reales en DigiCert.
- Activación de aprobaciones internas.
- Posible generación de costos o consumo de unidades.
- Creación de certificados adicionales.
- Alteración del proceso operativo actual.

### Recomendación

Evaluar solo en una fase posterior, con certificado de prueba, aprobación explícita y ambiente controlado.

---

## FA-02 - Revocar certificado

### API referencial

```http
PUT /certificate/{certificate_id}/revoke
```

### Motivo de exclusión

La revocación es una acción sensible y de alto impacto.

### Riesgos

- Interrupción de servicios.
- Pérdida de confianza del certificado.
- Impacto sobre aplicaciones productivas.
- Necesidad de recuperación operativa inmediata.

### Recomendación

No ejecutar dentro de la POC.

---

## FA-03 - Emitir nuevos certificados

### API referencial

```http
POST /order/certificate/...
```

### Motivo de exclusión

La emisión de nuevos certificados puede involucrar costos, validaciones de dominio, aprobaciones y gobierno interno.

### Riesgos

- Generación de certificados no planificados.
- Costos adicionales.
- Activación de validaciones de dominio.
- Riesgo de duplicidad en inventario.

### Recomendación

No solicitar permisos de emisión para la primera etapa.

---

# 11. Matriz de permisos por caso de prueba

| Caso | Método | Endpoint | Permiso requerido | ¿Solo lectura suficiente? | Comentario |
|---|---|---|---|---|---|
| CP-01 | N/A | Base URL | No aplica | No aplica | Solo conectividad. |
| CP-02 | GET | `/authorization/view_orders` | `view_orders` | Sí | Valida autorización. |
| CP-03 | GET | `/order/certificate` | Lectura Orders/Certificates | Sí | Inventario base. |
| CP-04 | GET | `/order/certificate/{order_id}` | Lectura Orders/Certificates | Sí | Detalle de orden. |
| CP-05 | GET | `/report/order/expiring` | Lectura Reports | Sí | Resumen de vencimientos. |
| CP-06 | GET | `/report/order` | Lectura Reports | Sí | Export CSV. |
| CP-07 | GET | `/certificate/download/order/{order_id}` | Lectura Certificates | Sí | Descarga certificado activo. |
| CP-08 | GET | `/certificate/download/order/{order_id}/format/{format_type}` | Lectura Certificates | Sí | Descarga por formato. |
| CP-09 | GET | `/certificate/{certificate_id}/download/platform` | Lectura Certificates | Sí | Descarga por certificado. |
| CP-10 | GET | `/certificate/{certificate_id}/chain` | Lectura Certificates | Sí | Consulta cadena. |
| CP-11 | GET | `/certificate/intermediates` | Lectura Certificates | Sí | Lista intermedios. |
| FA-01 | POST | `/order/certificate/{order_id}/reissue` | Escritura Orders | No | Fuera de alcance. |
| FA-02 | PUT | `/certificate/{certificate_id}/revoke` | Escritura Certificates | No | Fuera de alcance. |
| FA-03 | POST | `/order/certificate/...` | Escritura Orders | No | Fuera de alcance. |

---

# 12. Inventario interno requerido

Para que el workflow tenga valor operativo, la información obtenida desde DigiCert debe cruzarse con el inventario interno.

El inventario interno debe incluir, como mínimo, los siguientes campos:

| Campo | Uso dentro del flujo |
|---|---|
| Nombre del certificado | Identificación funcional. |
| Common Name / CN | Cruce con DigiCert. |
| SAN / DNS Names | Cruce con aplicaciones o endpoints. |
| Order ID | Cruce directo con DigiCert, si existe. |
| Certificate ID | Descarga o consulta específica. |
| Serial Number | Validación técnica. |
| Thumbprint | Comparación con certificado instalado. |
| Fecha de vencimiento | Cálculo de criticidad. |
| Aplicación asociada | Priorización operativa. |
| Servidor destino | Base para una fase de despliegue. |
| Tecnología destino | Apache, IIS, NGINX, Java, etc. |
| Ambiente | Producción, QA, desarrollo. |
| Owner o responsable | Notificación. |
| Correo del owner | Envío automático. |
| Criticidad | Priorización. |

---

# 13. Flujo propuesto en IBM Concert

El flujo propuesto debe ejecutarse de forma progresiva:

1. Validar conectividad hacia DigiCert.
2. Validar API Key y permiso `view_orders`.
3. Listar certificados activos emitidos.
4. Consultar detalle de certificados relevantes.
5. Obtener fecha de vencimiento y metadata técnica.
6. Cargar o leer inventario interno.
7. Cruzar información de DigiCert con inventario interno.
8. Calcular días restantes para vencimiento.
9. Clasificar certificados por criticidad.
10. Descargar certificado activo, si aplica.
11. Consultar cadena de certificado, si aplica.
12. Generar salida consolidada.
13. Notificar al owner o responsable.
14. Registrar evidencia del workflow.
15. Ejecutar instalación solo si existe una fase controlada y aprobada.

---

# 14. Criterios de criticidad sugeridos

Los siguientes umbrales pueden utilizarse como criterio inicial:

| Criticidad | Condición sugerida | Acción propuesta |
|---|---|---|
| Crítico | Certificado vencido o menor a 15 días | Notificación inmediata y seguimiento prioritario. |
| Alto | Menor a 30 días | Notificación al owner y responsable técnico. |
| Medio | Menor a 60 días | Programar atención. |
| Informativo | Menor a 90 días | Registrar en reporte preventivo. |
| Sin acción | Mayor a 90 días | Mantener en inventario. |

---

# 15. Validaciones técnicas posteriores a la descarga

Después de descargar un certificado, se deben realizar validaciones básicas antes de utilizarlo en una instalación o comparación.

### Validar fechas

```bash
openssl x509 -in certificado_descargado_${ORDER_ID}.pem -noout -dates
```

### Validar subject e issuer

```bash
openssl x509 -in certificado_descargado_${ORDER_ID}.pem -noout -subject -issuer
```

### Validar serial

```bash
openssl x509 -in certificado_descargado_${ORDER_ID}.pem -noout -serial
```

### Validar fingerprint

```bash
openssl x509 -in certificado_descargado_${ORDER_ID}.pem -noout -fingerprint -sha256
```

Estas validaciones permiten confirmar la identidad del certificado descargado y compararlo contra el certificado publicado en un endpoint o instalado en un servidor.

---

# 16. Validación contra endpoint web

Cuando exista un endpoint web asociado al certificado, se puede validar el certificado publicado por la aplicación.

### Comando sugerido

```bash
echo | openssl s_client -servername ejemplo.banco.com -connect ejemplo.banco.com:443 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -serial -fingerprint -sha256
```

### Qué valida esta prueba

- Certificado actualmente publicado por la aplicación.
- Fecha de expiración real observada desde el endpoint.
- Subject, issuer, serial y fingerprint.
- Diferencias entre certificado descargado y certificado instalado.

### Uso dentro del flujo

Esta validación permite:

- Confirmar si la renovación ya fue aplicada.
- Reducir validación manual.
- Registrar evidencia de cierre.
- Comparar certificado esperado versus certificado publicado.

### Permisos requeridos

No requiere permisos de DigiCert.

Requiere conectividad desde el servidor de ejecución o Remote Worker hacia el endpoint de la aplicación.

---

# 17. Requerimientos para Remote Worker

Para ejecutar el flujo completo, el Remote Worker debe cumplir los siguientes requerimientos:

| Requerimiento | Descripción |
|---|---|
| Salida HTTPS | Acceso a DigiCert por puerto 443. |
| Resolución DNS | Resolución de dominios DigiCert y endpoints internos, si aplica. |
| Proxy | Configuración de proxy corporativo, si existe. |
| Acceso a inventario | Acceso al archivo CSV/Excel/SharePoint o fuente definida. |
| Acceso a servidores destino | Solo para fase de instalación o validación controlada. |
| SSH / WinRM | Solo si se automatizará instalación en Linux o Windows. |
| Gestión de secretos | Uso seguro de API Key y credenciales. |
| Logs controlados | Evitar impresión de secretos o información sensible. |
| Herramientas técnicas | `curl`, `openssl`, cliente de proxy si aplica, utilitarios de sistema. |

---

# 18. Checklist previo a la ejecución

Antes de iniciar las pruebas, se debe validar:

- [ ] Se confirmó la instancia correcta de DigiCert: US o Europe.
- [ ] Se generó una API Key temporal.
- [ ] La API Key está asociada preferentemente a un usuario de servicio.
- [ ] La API Key cuenta con permisos de solo lectura.
- [ ] Se confirmó si existe restricción por división, container o grupo.
- [ ] Se definió dónde se almacenará la API Key de forma segura.
- [ ] El Remote Worker tiene salida HTTPS hacia DigiCert.
- [ ] Se validó si existe proxy corporativo.
- [ ] Se definió el inventario interno a utilizar.
- [ ] Se identificó al menos un certificado de prueba.
- [ ] Se definieron los criterios de criticidad.
- [ ] Se definió qué evidencias se deben guardar.
- [ ] Se confirmó que no se ejecutarán operaciones de escritura en DigiCert.

---

# 19. Evidencias mínimas por ejecución

Cada ejecución debe dejar evidencia suficiente para validar el resultado.

| Evidencia | Descripción |
|---|---|
| Fecha y hora | Momento de ejecución de la prueba. |
| Servidor de ejecución | Host, Remote Worker o ambiente desde donde se ejecutó. |
| Endpoint consumido | Endpoint de DigiCert utilizado. |
| Método HTTP | GET, POST, PUT, DELETE, según corresponda. |
| Código HTTP | Código de respuesta recibido. |
| Archivo generado | JSON, CSV o certificado descargado. |
| Resultado funcional | Autorizado, listado obtenido, certificado descargado, etc. |
| Observaciones | Errores, limitaciones o datos faltantes. |
| Responsable de ejecución | Persona o equipo que ejecutó la prueba. |

No se debe guardar la API Key en la evidencia.

---

# 20. Pedido mínimo de accesos

Para ejecutar los casos de prueba de la primera etapa, se requiere lo siguiente:

```text
API Key temporal de DigiCert CertCentral, preferentemente asociada a un usuario de servicio, con permisos de solo lectura / View Only.

La API Key será utilizada únicamente para validar consultas de inventario, detalle de órdenes, vencimientos, descarga de certificado activo y consulta de cadena/intermedios.

No se requiere permiso para emitir, reemitir, revocar, modificar, eliminar certificados ni administrar usuarios.

También se requiere confirmar la URL base de la instancia DigiCert correspondiente y si la API Key estará restringida a una división, container o conjunto controlado de certificados.
```

---

# 21. Alcance mínimo viable de demo

Si la API Key es habilitada, el alcance mínimo viable debe considerar:

1. Validar API Key.
2. Listar certificados activos.
3. Seleccionar certificados próximos a vencer.
4. Cruzar con inventario interno.
5. Clasificar por criticidad.
6. Descargar certificado activo como evidencia.
7. Consultar cadena del certificado.
8. Generar salida consolidada.
9. Notificar al owner o responsable.

Este alcance permite demostrar valor sin requerir permisos de escritura ni ejecutar cambios sobre DigiCert.

---

# 22. Fallback si no se obtiene API Key

Si no se obtiene una API Key dentro del plazo disponible, se puede ejecutar un flujo alternativo con archivo exportado.

Opciones de entrada:

- Export CSV desde DigiCert.
- Inventario actual en SharePoint.
- Archivo Excel controlado.
- Archivo anonimizado.
- Muestra de certificados previamente descargados.

Con este fallback se puede validar:

- Carga de inventario.
- Cálculo de vencimientos.
- Priorización por criticidad.
- Notificación a responsables.
- Trazabilidad del flujo.

La integración directa con DigiCert quedaría pendiente hasta contar con la API Key.

---

# 23. Conclusión

El alcance recomendado para la primera etapa consiste en validar operaciones de consulta y descarga mediante API Key de solo lectura.

Este enfoque permite obtener inventario, validar vencimientos, clasificar criticidad, consultar detalle técnico, descargar certificados activos y consultar cadena/intermedios sin modificar información en DigiCert.

Las operaciones de emisión, reemisión, revocación o modificación deben mantenerse fuera del alcance inicial, debido a que requieren permisos de escritura y pueden generar impacto operativo.

La instalación o renovación en servidores Apache/IIS debe ejecutarse únicamente como fase posterior o prueba controlada, utilizando servidores no productivos o servicios clonados.

---

# 24. Referencias oficiales

- DigiCert CertCentral APIs - Authentication: https://dev.digicert.com/certcentral-apis/authentication.html
- DigiCert Services API - Check permission: https://dev.digicert.com/certcentral-apis/services-api/authorization/check-permission.html
- DigiCert Services API - List orders: https://dev.digicert.com/certcentral-apis/services-api/orders/list-orders.html
- DigiCert Services API - Order info: https://dev.digicert.com/certcentral-apis/services-api/orders/order-info.html
- DigiCert Services API - Download certificate by order_id: https://dev.digicert.com/certcentral-apis/services-api/certificates/download-certificate-order_id.html
- DigiCert Services API - Download certificate by format and order_id: https://dev.digicert.com/certcentral-apis/services-api/certificates/download-certificate-by-format-order_id.html
- DigiCert Services API - Download certificate by certificate_id: https://dev.digicert.com/certcentral-apis/services-api/certificates/download-certificate.html
- DigiCert Services API - Certificate chain: https://dev.digicert.com/certcentral-apis/services-api/certificates/certificate-chain.html
- DigiCert Services API - List intermediates: https://dev.digicert.com/certcentral-apis/services-api/certificates/list-intermediates.html
- DigiCert Services API - Expiring orders and certificates: https://dev.digicert.com/certcentral-apis/services-api/reports/expiring-orders-and-certificates.html
- DigiCert Services API - Order report: https://dev.digicert.com/certcentral-apis/services-api/reports/order-report.html
