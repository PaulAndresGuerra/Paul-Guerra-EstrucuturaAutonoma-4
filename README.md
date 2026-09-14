# Listas Enlazadas — Sistema de Clínica

Unidad 2, Tema 1 de Estructuras de Datos: TAD y listas enlazadas. Tres módulos independientes de un aplicativo para una clínica, cada uno resuelto con el tipo de lista que corresponde a la naturaleza de su flujo de información.

Toda la gestión interna se hace con nodos y punteros propios. No se usan listas nativas de Python en ninguno de los tres ejercicios.

## Los tres módulos

### 1. Historial de atenciones — lista enlazada simple

Registro cronológico de pacientes que ya terminaron su consulta. Los nuevos registros se insertan siempre al final, de modo que el recorrido simple devuelve el historial en orden.

| Método | Qué hace |
| --- | --- |
| `insertar_al_final` | Recorre hasta el último nodo y engancha el nuevo |
| `mostrar_historial_completo` | Recorrido simple de cabeza a cola |
| `filtrar_por_monto` | Muestra solo las consultas por encima de un valor ingresado |

### 2. Sala de espera — lista doblemente enlazada

Turnos de pacientes en espera. Los dos punteros por nodo permiten avanzar y retroceder por la fila, algo que una lista simple no resuelve.

| Método | Qué hace |
| --- | --- |
| `llegada_paciente` | Alta de un turno al final de la fila |
| `ver_siguiente` / `ver_anterior` | Navegación en ambos sentidos |
| `prioridad_emergencia` | Reubica un turno al frente de la fila |

### 3. Monitoreo de signos vitales — lista doble circular

Pacientes conectados a monitoreo continuo. La estructura circular permite recorrer indefinidamente a todos los pacientes sin llegar nunca a un extremo, que es exactamente el comportamiento de una ronda de monitoreo.

| Método | Qué hace |
| --- | --- |
| `conectar_paciente` / `desconectar_paciente` | Alta y baja manteniendo el cierre del ciclo |
| `siguiente_paciente` / `anterior_paciente` | Ronda continua en ambos sentidos |
| `generar_reporte_criticos` | Filtra los pacientes fuera de rango |

## Ejecución

Cada ejercicio está en su propio notebook. Abrir el que corresponda y ejecutar las celdas en orden.

## Autores

Paúl Guerra, Estefanía Grijalva e Israel Ferigra.

---

**Paúl Andrés Guerra Vicuña** · Estructuras de Datos · Ingeniería en Ciencias de Datos e Inteligencia Artificial · Universidad Nacional de Chimborazo (UNACH)
