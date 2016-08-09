# Parkiller Demo API

Las llamadas para el geoposicionamiento quedaron inconclusas ya que el sistema actualiza la base de datos con el nuevo origen pero no se terminó la integración al websocket.

**API Cliente**  
> Endpoint: URL_API/clients/{id}/move donde id es el identificador del marcador en el mapa. Esta llamada es de tipo PUT y recibe como data un JSON no la latitud y la longitud a donde se desea desplazar.  

**API Conductor**  
> Endpoint: URL_API/drivers/{id}/move donde id es el identificador del marcador en el mapa. Esta llamada es de tipo PUT y recibe como data un JSON no la latitud y la longitud a donde se desea desplazar.  