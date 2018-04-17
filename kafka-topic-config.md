
# Criterios de particionamiento del topic de Kafka
## Indice
  * Consideraciones previas
  * Configuración del topic
    * Número de particiones
    * Otras consideraciones
  * Acrónimos y Términos
  * referencias

## Consideraciones previas

Es necesario calcular el througput de los datos para configurar un topic

## Configuración del topic

### Número de particiones

El número de particiones se pueden calcular en función de una o varios factores:
* **Throughput del canal**, es decir la cantidad de bytes por segundo
* **Retención** que se quiere tener por topic
* **Nivel de paralelismo** que se desea tener en las aplicaciones que utilizan el canal
* **Throughput máximo del consumidor/productor**, capacidad máxima de los productores y consumidores de producir y consumir

**Throughput del canal**: Según experiencias anteriores y de otras compañías[2]. Según el throughput del canal, se puede calcular una cantidad mínima de particiones igual a los MBps esperados, una partición por cada 1 MBps, es decir:

```
particiones = t
* t: throughput en MBps
```

**Retención del topic**: La retención de un topic determina el número de particiones ya que si el tamaño de las particiones es demasiado grande, el rendimiento a la hora de replicar la información o recuperarse en caso de fallo. Debe buscarse no sobrepasar un tamaño máximo 25 GB[4] para cada partición. Por tanto, el número de particiones mínimas dependiendo de este valor se puede calcular de la siguiente fórmula

```
particiones = t * time / 25
* t: throughput del canal en Gygabytes x segundo
* time: tiempo máximo de retención que se quiere mantener.
* 25: número mágico que indica el tamaño máximo de una partición
```

**Nivel de paralelismo**: El número de particiones condiciona la paralelización máxima a nivel de consumidor que se puede conseguir, es decir, el número máximo de consumidores, para un mismo grupo, que pueden leer de un topic es el número de particiones de topic. Por tanto el mínimo de particiones debe ser el máximo de consumidores por grupo

```
particiones = max(numberOfConsumers1, numberOfConsumers2,...)
* numberOfConsumer{n}: Número de consumidores de cada uno de los grupos
```

**Throughput máximo del consumidor/productor** Un productor/consumidor simple es capaz de enviar/leer un volumen de información concreta. El número de particiones debe ser al menos capaz de leer/producir el througput del topic. Algunos benchmark establecen el valor máximo de lectura/escritura por un consumidor/productor en 10 MBps[1]

```
particiones = max(t/c, t/p)
t: throughput del canal
c: capacidad de lectura de un consumidor simple
p: capacidad de escritura de un productor simple
```

**Calculo final**: El número de particiones total debería ser al menos el valor mayor de los factores que se consideren relevantes.

#### Otros aspectos a tener en cuenta:

Existe riesgo de **perdida** de mensajes cuando se **redimensiona** un topic donde los mensajes son publicados con **clave**. Para mitigar esta posibilidad es necesario tener en cuenta las necesidades futuras del topics.

A la hora de calcular el número de topics en base al **Throughput del canal** y al **Throughput máximo del consumidor/productor** , si el canal tiene muchos picos, con el valor the througput del pico más alto


### Otras consideraciones

* Ha de usarse compresión siempre que sea posible
* Para evitar altas latencias en los brokers de kafka, el número de particiones máximas por broker, dato recomendando por confluence[1][3], no debe sobrepasar la siguiente  fórmula: 100 \* r \* b, Donde "b" es el número de brokers y "r" es el factor de replicación.[5]  
* En entornos **productivos** es recomendable configurar la retención de un topic en base al tiempo. (retention.ms)
* En entornos **pre productivos** y **desarrollo** es recomendable configurar la retención del topic en función del tamaño de retención. (retention.bytes)

## Acrónimos y Términos

* Throughput: Volumen de información por tiempo, i.e. Mbps

## referencias

* [1] https://www.confluent.io/blog/how-to-choose-the-number-of-topicspartitions-in-a-kafka-cluster/
* [2] https://quickbooks-engineering.intuit.com/lessons-learnt-from-netflix-keystone-pipeline-with-trillions-of-daily-messages-64cc91b3c8ea
* [3] https://qiita.com/tily/items/dcb7fad0ddc078321f8b. [Traducción](https://translate.google.com/translate?sl=auto&tl=es&js=y&prev=_t&hl=es&ie=UTF-8&u=https%3A%2F%2Fqiita.com%2Ftily%2Fitems%2Fdcb7fad0ddc078321f8b&edit-text=)
* [4] https://es.slideshare.net/HadoopSummit/apache-kafka-best-practices
* [5] https://es.slideshare.net/Hadoop_Summit/kafka-to-the-maxka-kafka-performance-tuning
