Los servicios de cómputo en la nube elegidos para la realización de este proyecto fueron los siguientes:
* Google Cloud
* Digital Ocean
* Vultr

A continuación se muestran los resultados de los tiempos de ejecución vs. el número de threads, por cada uno de los códigos correspondientes, a fin de encontrar el número óptimo de threads para cada código en cada equipo de cómputo. Clic [aquí](https://docs.google.com/spreadsheets/d/1Z0sxh3q16j4gDFKdUVQOcX7egEJ0V2ukOj7v3aOJkLY/edit#gid=687198738) para ver la lista completa de registros de tiempos de ejecución vs. el número de threads.

# Google Cloud
![image](https://user-images.githubusercontent.com/38736789/142965430-19b3391b-0d9d-4dd5-84fc-5650a68467ce.png)
##  Especificaciones de máquina virtual en la nube.
```
OS: Debian GNU/Linux 10 (buster)
Procesador: Intel Skylake
RAM: 4GB
Almacenamiento: 10GB
CPU: 2 CPUs virtuales (1 núcleo compartido)
```
##  Precio.
$0 prueba gratuita por 90 días.
$28.65USD al mes.
 
##  Gráficas de resultados y #threads óptimo.
### Integración

Número de threads óptimo: 100

Tiempo: 0.817seg

![image](https://user-images.githubusercontent.com/38736789/142959185-ea18a61c-dd40-41aa-a20d-9199646d9061.png)

### Escala de grises

Número de threads óptimo: 1

Tiempo: 0.459seg

![image](https://user-images.githubusercontent.com/38736789/142959192-a5b642f0-7691-41d0-98b5-cff42ebcb771.png)

### Efecto blurring

Número de threads óptimo: 1

Tiempo: 12.056seg

![image](https://user-images.githubusercontent.com/38736789/142959201-10ecbc01-ff17-41e1-adea-693c985cbc99.png)

# Digital Ocean

![image](https://user-images.githubusercontent.com/48254222/142958308-f58dec5f-f53a-4071-94e8-48d5b8ed577e.png)

##  Especificaciones de máquina en nube.

```
OS: Ubuntu 20.04 (LTS) x64
Procesador: Basic - Premium AMD 
Ram: 1GB
Memoria: 25GB SSD
CPU: 1 CPU virtual
```

## Precio.
$0 prueba gratuita por 15 días.
$6 dólares al mes

##  Gráficas de resultados y #threads óptimo.
### Integración

Número de threads óptimo: 290

Tiempo: 0.540seg

<img width="595" alt="int" src="https://user-images.githubusercontent.com/48254222/142963464-bfd82a58-c839-4311-b7df-f8c2df29067f.png">


### Escala de grises

Número de threads óptimo: 1

Tiempo: 0.306seg

<img width="595" alt="esc" src="https://user-images.githubusercontent.com/48254222/142963461-0db3adfd-4289-430f-af1f-3caab23ffc41.png">


### Efecto blurring

Número de threads óptimo: 1

Tiempo: 9.756seg

<img width="596" alt="blur" src="https://user-images.githubusercontent.com/48254222/142963460-787a20b9-3997-43fe-89f5-441846394aef.png">

# Vultr

![image](https://user-images.githubusercontent.com/48254222/142965117-b261d4a8-0a7d-41fa-9f51-ca16668aae80.png)

##  Especificaciones de máquina en nube.
```
OS: Ubuntu 18.04 x64
Ram: 2048 MB
Memoria: 55GB SSD
CPU: 1 CPU virtual
```
##  Precio.
$10 dólares al mes
##  Gráficas de resultados y #threads óptimo.
### Integración

Número de threads óptimo: 1

Tiempo: 1.408seg

<img width="597" alt="curvvult" src="https://user-images.githubusercontent.com/48254222/142965496-57493e73-28f8-4681-8f22-aea4a9fe644a.png">

### Escala de grises

Número de threads óptimo: 1

Tiempo: 0.176seg

<img width="598" alt="escvult" src="https://user-images.githubusercontent.com/48254222/142965500-55e8970d-bbfe-4b39-8e80-b5ebb24b285b.png">

### Efecto blurring

Número de threads óptimo: 1

Tiempo: 4.401seg

<img width="595" alt="blurvult" src="https://user-images.githubusercontent.com/48254222/142965498-05a5d7db-9b94-46fe-b15e-83c6593641b6.png">
