Los servicios de cómputo en la nube elegidos para la realización de este proyecto fueron los siguientes:
* Google Cloud
* Digital Ocean
* Vultr

A continuación se muestran los resultados de los tiempos de ejecución vs. el número de threads, por cada uno de los códigos correspondientes, a fin de encontrar el número óptimo de threads para cada código en cada equipo de cómputo. Clic [aquí](https://docs.google.com/spreadsheets/d/1Z0sxh3q16j4gDFKdUVQOcX7egEJ0V2ukOj7v3aOJkLY/edit#gid=687198738) para ver la lista completa de registros de tiempos de ejecución vs. el número de threads.

# Google Cloud
##  Especificaciones de máquina virtual en la nube.
```
OS: Debian GNU/Linux 10 (buster)
Procesador: Intel Skylake
Ram: 4GB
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

<img width="596" alt="curv" src="https://user-images.githubusercontent.com/48254222/142959461-fdd81427-0a78-44e7-83d7-af2fd3b10a68.png">



### Escala de grises

Número de threads óptimo: 1

Tiempo: 0.306seg

<img width="595" alt="esc" src="https://user-images.githubusercontent.com/48254222/142959460-df179e63-2b84-455e-999c-c93495a4c630.png">



### Efecto blurring

Número de threads óptimo: 1

Tiempo: 9.756seg

<img width="597" alt="blur" src="https://user-images.githubusercontent.com/48254222/142959455-f9f26fe1-47a0-4b24-9a6e-190cd2f0d79d.png">


# Vultr
##  Especificaciones de máquina en nube.
##  Precio.
##  Gráficas de resultados y #threads óptimo.
### Integración
### Escala de grises
### Efecto blurring