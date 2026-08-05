

[![oosmetrics](https://api.oosmetrics.com/api/v1/badge/achievement/3fc5f86e-057c-416f-87bd-99026f8ec16d.svg)](https://oosmetrics.com/repo/alexhraber/flowhawk)
[![🦀 Decapod](https://img.shields.io/badge/🦀%20Decapod-v0.66.3-dc2626)](https://github.com/DecapodLabs/decapod)

# FlowHawk

```text
 ███████ ██       ██████  ██     ██ ██   ██  █████  ██     ██ ██   ██ 
 ██      ██      ██    ██ ██     ██ ██   ██ ██   ██ ██     ██ ██  ██  
 █████   ██      ██    ██ ██  █  ██ ███████ ███████ ██  █  ██ █████   
 ██      ██      ██    ██ ██ ███ ██ ██   ██ ██   ██ ██ ███ ██ ██  ██  
 ██      ███████  ██████   ███ ███  ██   ██ ██   ██  ███ ███  ██   ██ 

          🦅 MONITOR DE SEGURIDAD DE RED IMPULSADO POR eBPF 🦅
```

## Plataforma Moderna de Seguridad de Red

**FlowHawk** es una **plataforma moderna de código abierto para monitoreo de seguridad de red impulsada por eBPF**, diseñada para la protección de infraestructura crítica. Aprovechando el procesamiento avanzado de paquetes en espacio de kernel y la detección de amenazas con aprendizaje automático, FlowHawk ofrece una visibilidad sin precedentes sobre los patrones de tráfico de red y las anomalías de seguridad.

> **"Ataca rápido, ve todo. FlowHawk sobrevuela tu red, detectando amenazas con la precisión de un ave rapaz en caza."**

### Stack Tecnológico Principal

- **🔥 Integración de eBPF en el Kernel**: Procesamiento de paquetes zero-copy a velocidad de línea
- **⚡ Ruta de Alto Rendimiento XDP**: Análisis de paquetes con latencia submicrosegundo
- **🧠 Motor de Aprendizaje Automático**: Detección adaptativa de anomalías de comportamiento
- **🌐 Compatibilidad Multiplataforma**: Despliegue universal en Unix mediante contenedores

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Go Version](https://img.shields.io/badge/go-1.23+-blue.svg)
![Platform](https://img.shields.io/badge/platform-Unix%20%7C%20macOS%20%7C%20Linux-green.svg)
![eBPF](https://img.shields.io/badge/eBPF-enabled-orange.svg)

## ¿Qué Hace Especial a FlowHawk?

**FlowHawk** combina la **aguda visión de un halcón de caza** con el **procesamiento de paquetes ultrarrápido de eBPF** para ofrecer un monitoreo de seguridad de red sin igual.

### Velocidad Relámpago

- **Más de 10 millones de paquetes por segundo** de capacidad de procesamiento
- **Latencia submicrosegundo** con XDP (eXpress Data Path)
- Análisis de paquetes **zero-copy** directamente en espacio de kernel

### Detección con Visión de Águila

- **Detección de amenazas multi-motor** (basada en reglas + IA/ML)
- **Puntuación de anomalías en tiempo real** con umbrales adaptativos
- **Motor de reglas personalizado** con coincidencia de patrones flexible

### Caza con Precisión

- **Detección de escaneos de puertos** (rápidos, sigilosos, horizontales)
- **Identificación de ataques DDoS** (volumétricos y de amplificación)
- **Seguimiento de actividad de botnets** (patrones de baliza C2)
- **Monitoreo de exfiltración de datos** (anomalías de tráfico)

## Inicio Rápido

### Prerrequisitos

- **Sistema Operativo basado en Unix**: Linux, macOS, FreeBSD u otras variantes de Unix
- **Contenedores**: Docker o entorno de ejecución de contenedores compatible
- **Go 1.23+** (para compilaciones desde código fuente)
- **Soporte para eBPF**: Kernel moderno con capacidades de eBPF (Linux 4.15+, o despliegue en contenedores)

### Comienza la Caza

Compilar FlowHawk
```bash
docker build -t flowhawk:latest .
```

## Modos de Seguridad

FlowHawk opera en dos modos de caza distintos:

### 🟢 **Modo de Entrenamiento** (Recomendado)
*Seguro para desarrollo y demostraciones*

Lanzar en modo de entrenamiento (datos simulados seguros) y acceder al nido (panel de control)
```bash
docker run -d \
  --name flowhawk \
  -p 8080:8080 \
  -e SKIP_ROOT_CHECK=1 \
  flowhawk:latest

open http://localhost:8080
```

**Características del Modo de Entrenamiento:**
- ✅ **Seguro**: No requiere privilegios del sistema
- ✅ **Aislado**: No puede afectar al sistema host  
- ✅ **Funcional**: Pruebas completas de UI/API
- ✅ **Realista**: Datos simulados dinámicos
- ⚠️ **Limitado**: Sin monitoreo real de red

---

### 🔴 **Modo de Caza** - ⚠️ **RIESGOS DE SEGURIDAD**

> **🚨 ADVERTENCIA: ¡El modo de caza habilita eBPF real con implicaciones de seguridad significativas!**
>
> **Antes de soltar al halcón, entiende estos riesgos:**
>
> 1. **🔥 Acceso a Nivel de Kernel**: Acceso directo a la memoria del kernel
>    - Riesgo: Caídas del sistema o kernel panics
>    - Riesgo: Acceso a datos sensibles del kernel
>
> 2. **👁️ Visibilidad Total de Red**: Ve TODO el tráfico del host
>    - Riesgo: Exposición de contraseñas, claves API y datos privados
>    - Riesgo: Violaciones de privacidad e intercepción de datos
>
> 3. **🔓 Escape de Contenedor**: Modo privilegiado = acceso casi root
>    - Riesgo: Acceso al sistema de archivos del host y carga de módulos del kernel
>    - Riesgo: Romper las barreras de aislamiento del contenedor
>
> 4. **💥 Agotamiento de Recursos**: Potencial de consumo ilimitado
>    - Riesgo: Agotamiento de memoria por el crecimiento de mapas BPF
>    - Riesgo: Picos de CPU por bucles de procesamiento
>
> **Solo libera el modo de caza si:**
> - Comprendes y aceptas plenamente estos riesgos de seguridad
> - Has implementado mitigaciones de seguridad adecuadas
> - Necesitas monitoreo real de red (no solo pruebas)
> - Estás ejecutándote en un entorno controlado y aislado

⚠️ ADVERTENCIA DE SEGURIDAD: ¡Libera al halcón con responsabilidad! ⚠️
```bash
docker run -d \
  --name flowhawk \
  --privileged \
  --user root \
  -p 8080:8080 \
  flowhawk:latest
```

**Características del Modo de Caza:**
- ✅ **Monitoreo Real**: Análisis real de tráfico de red
- ✅ **eBPF Completo**: Capacidades de alto rendimiento completas
- ⚠️ **Alto Riesgo**: Implicaciones de seguridad significativas
- ⚠️ **Privilegiado**: Requiere root y contenedor privilegiado

## 🔐 Mitigaciones de Seguridad

Si debes usar el modo de caza, implementa estas medidas de entrenamiento del halcón:

### Privilegios Mínimos
Usar capacidades específicas en lugar de --privileged
```bash
docker run -d \
  --name flowhawk \
  --cap-add=BPF \
  --cap-add=NET_ADMIN \
  --cap-add=SYS_ADMIN \
  --cap-drop=ALL \
  --read-only \
  --tmpfs /tmp \
  --device=/dev/bpf \
  -p 8080:8080 \
  flowhawk:latest
```

### Restricciones de Recursos
Limitar el apetito del halcón
```bash
docker run -d \
  --name flowhawk \
  --memory=512m \
  --cpus=1.0 \
  --pids-limit=100 \
  # ... otras banderas de seguridad
```

## ⚙️ Configuración

### Configuración Básica de Caza

```yaml
# Interfaz de red y configuraciones de eBPF
ebpf:
  xdp:
    interface: "eth0"
    mode: "native"  # native, skb, hw
    enable: true
  tc:
    direction: "both"  # ingress, egress, both
    enable: true

# Parámetros de monitoreo
monitoring:
  sampling_rate: 1000      # 1 de cada N paquetes
  flow_timeout: 300s       # Expiración de flujo
  max_flows: 1000000       # Límite de memoria

# Configuración de detección de amenazas
threats:
  enable: true
  port_scan:
    enable: true
    threshold: 100         # conexiones por minuto
  ddos:
    enable: true
    pps_threshold: 100000  # paquetes por segundo
    bps_threshold: 1000000000  # 1 Gbps

# Configuración de alertas
alerts:
  enable: true
  webhook_url: "https://hooks.slack.com/..."
  severity_threshold: "medium"

# Configuraciones del panel
dashboard:
  listen_addr: ":8080"
  enable_auth: false
  retention_days: 7
```

## 🎯 Ejemplos Reales de Caza

### Detección de Escaneo de Puertos
```bash
# FlowHawk detecta patrones de escaneo al instante:

2024-01-15 10:30:15 AMENAZA: Escaneo de Puertos desde 192.168.1.100
- Patrón: Escaneo rápido (127 puertos en 30s)
- Gravedad: Alta
- Objetivos: 192.168.1.10
```

### Detección de Ataques DDoS
```bash
# Ataque volumétrico detectado:
2024-01-15 11:15:33 AMENAZA: Ataque DDoS dirigido a 192.168.1.10
- Tipo: Ataque distribuido (1.2M PPS desde 500 fuentes)
- Gravedad: Crítica
- Protocolo: UDP (amplificación DNS)
```

### Detección de Anomalías con IA/ML
```bash
# Anomalía de comportamiento detectada:
2024-01-15 12:20:45 AMENAZA: Anomalía IA/ML desde 10.0.1.25
- Puntuación de anomalía: 4.7 (umbral: 2.5)
- Patrón: Tamaños y tiempos de paquetes inusuales
- Confianza: 89%
```

## 📊 Métricas de Rendimiento

### Estadísticas de Caza
- **Modo Nativo XDP**: Más de 10M PPS en hardware moderno
- **Uso de Memoria**: Huella de memoria de usuarios <100MB  
- **Sobrecarga de CPU**: <5% con tráfico sostenido de 1Gbps
- **Latencia**: <1μs de tiempo de procesamiento de paquetes

### Escalabilidad
- **Seguimiento de Flujos**: Más de 1M flujos concurrentes
- **Detección de Amenazas**: Análisis en tiempo real hasta 10Gbps
- **Panel**: Más de 1000 conexiones WebSocket concurrentes

## 🛠️ Desarrollo

### Configuración para Desarrolladores

FlowHawk incluye flujos de trabajo CI/CD integrales y herramientas de desarrollo:

Configurar entorno de desarrollo (incluye hooks de git)
```bash
make dev-setup
```

Ejecutar pruebas
```bash
make test
```

Ejecutar todas las pruebas, incluidas las de integración
```bash
make test-all
```

Ejecutar pruebas con cobertura
```bash
make test-coverage
```

Ejecutar linting
```bash
make lint
```

Formatear código
```bash
make format
```

### Hooks de Git

FlowHawk incluye hooks pre-commit que automáticamente:
- Formatean código Go con `gofmt`
- Ejecutan `go vet` para análisis estático
- Ejecutan linting con `golangci-lint`
- Ejecutan la suite completa de pruebas
- Verifican problemas comunes (declaraciones de depuración, archivos grandes)

Para configurar los hooks de git:
Inicializar repositorio git (si no se ha hecho)
```bash
git init
```

Configurar hooks de git
```bash
./scripts/setup-git-hooks.sh
```

O usar el objetivo make
```bash
make dev-setup
```

### Flujos de Trabajo CI/CD

FlowHawk incluye flujos de trabajo de GitHub Actions para:

- **Integración Continua** (`.github/workflows/ci.yml`)
  - Pruebas de Go multi-versión (1.23+)
  - Linting con golangci-lint
  - Escaneo de seguridad con Gosec y Trivy
  - Informes de cobertura de código a Codecov
  - Verificación de compilación de Docker

- **Gestión de Versiones** (`.github/workflows/release.yml`)
  - Compilación automatizada de binarios para múltiples plataformas
  - Publicación de imágenes Docker en GitHub Container Registry
  - GitHub Releases con checksums

- **Gestión de Dependencias** (`.github/workflows/dependabot-automerge.yml`)
  - Actualización automatizada de dependencias vía Dependabot
  - Fusión automática para actualizaciones menores/patch después de pruebas

### Estrategia de Pruebas

FlowHawk sigue un enfoque de pruebas integral:

- **Pruebas Unitarias**: Ubicadas en `tests/unit/` con subdirectorios específicos por paquete
- **Pruebas de Integración**: Pruebas de extremo a extremo de componentes principales
- **Pruebas de Rendimiento (Benchmark)**: Validación de rendimiento para caminos críticos
- **Pruebas de Seguridad**: Escaneo de vulnerabilidades y validación de código seguro

Objetivos de cobertura:
- General: Cobertura de declaraciones del 80%+
- Paquetes centrales: Cobertura de declaraciones del 90%+
- Componentes de seguridad críticos: Cobertura de declaraciones del 95%+

### Compilación desde Código Fuente
Preparar el entorno
```bash
go mod download
```

Compilar el binario
```bash
go build -o flowhawk ./cmd/flowhawk
```

Liberar al halcón
```bash
sudo ./flowhawk -config ./configs/development.yaml
```

### Comandos de Caza
Mostrar versión
```bash
flowhawk -version
```

Interfaz personalizada
```bash
flowhawk -interface eth1
```

Configuración personalizada
```bash
flowhawk -config /etc/flowhawk/config.yaml
```

## 🌐 Acceso al Panel

**Abre tu navegador en: http://localhost:8080**

### Características:
- **🔴 Feed en vivo de amenazas** - Alertas de seguridad en tiempo real
- **📊 Análisis de flujos de red** - Patrones de tráfico y estadísticas  
- **⚡ Métricas de rendimiento** - Monitoreo de salud del sistema
- **🎯 Línea de tiempo de amenazas** - Análisis histórico de ataques
- **🔍 Búsqueda de flujos** - Explorar conexiones específicas

## 🦅 La Filosofía de FlowHawk

*"Un halcón no solo ve movimiento, ve patrones, predice el comportamiento y ataca con precisión. FlowHawk lleva esta misma inteligencia depredadora a la seguridad de redes."*

- **🎯 Precisión**: Cada paquete importa, cada amenaza es rastreada
- **⚡ Velocidad**: Atacar antes de que las amenazas puedan establecerse  
- **👁️ Visión**: Ver todo el panorama de la red desde arriba
- **🧠 Inteligencia**: Aprender, adaptarse y mejorar con el tiempo

## 🤝 Contribuir

¡Damos la bienvenida a otros cazadores! Consulta [CONTRIBUTING.md](CONTRIBUTING.md) para las directrices.

### Hoja de Ruta de Desarrollo
- [ ] Soporte para IPv6
- [ ] Marca de tiempo por hardware
- [ ] Inferencia de IA acelerada por GPU
- [ ] Despliegue en clúster multi-nodo
- [ ] Aplicación móvil para alertas

## 📄 Licencia

Este proyecto está licenciado bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.

## 🙏 Agradecimientos

- **Comunidad eBPF** - Por el increíble ecosistema eBPF
- **Proyecto Cilium** - Por las excelentes bibliotecas Go de eBPF
- **Desarrolladores del Kernel Linux** - Por hacer posible eBPF
- **Investigadores de Seguridad** - Por la inteligencia de amenazas y patrones

## 📞 Soporte y Comunidad

- **🏠 Inicio**: [Documentación de FlowHawk](docs/)
- **🐛 Problemas**: [GitHub Issues](https://github.com/alexhraber/flowhawk/issues)  
- **💬 Discusiones**: [GitHub Discussions](https://github.com/alexhraber/flowhawk/discussions)
- **🔒 Seguridad**: alexhraber@gmail.com

---

**🦅 Construido con la precisión de un halcón de caza y el poder de eBPF**

*Caza con sabiduría. Monitorea con precisión. Ataca con rapidez.*
