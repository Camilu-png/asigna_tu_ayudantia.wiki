# Decisión de Algoritmo de Firmado de Tokens JWT

## Algoritmo Elegido: HS256 (HMAC SHA-256)

### Contexto del Proyecto

"Asigna Tu Ayudantía" es una aplicación con las siguientes características:
- **Frontend:** React + TypeScript
- **Backend:** FastAPI (Python)
- **Arquitectura:** Monolítica (un solo servidor)
- **Funcionalidad principal:** Asignación de ayudantías académicas
- **Complemento:** Chat con IA de apoyo

### Por qué HS256

#### 1. Simplicidad de Implementación

HS256 utiliza una clave secreta compartida (`SECRET_KEY`) que se configura una sola vez en el servidor. No requiere generar ni gestionar pares de claves RSA.

```python
# Firmado con HS256
SECRET_KEY = os.getenv("SECRET_KEY")
jwt.encode(payload, SECRET_KEY, algorithm="HS256")
```

#### 2. Adecuado para Arquitectura Monolítica

Al haber un único servidor que:
- Emite los tokens
- Valida los tokens
- Consume su propia API

No existe necesidad de distribuir la clave de verificación a otros servicios. La clave permanece exclusivamente en el backend.

#### 3. Rendimiento

HS256 es significativamente más rápido que RS256:
- **HS256:** ~10,000 operaciones/segundo
- **RS256:** ~1,000 operaciones/segundo

Para una aplicación de este tamaño, la diferencia es irrelevante, pero demuestra la eficiencia de HMAC.

#### 4. Mantenimiento

- Una sola variable de entorno (`SECRET_KEY`)
- Rotación simple: solo cambiar la variable
- Sin riesgo de exponer claves públicas/privadas

### Cuándo Plantear Modificarla

Esta decisión debería reevaluarse si:

1. **Escalabilidad horizontal:** Se agregan múltiples instancias del servidor
2. **Microservices:** Se divide el backend en servicios independientes
3. **API pública:** Se permite que aplicaciones de terceros consuman la API
4. **OAuth/OpenID:** Se implementa autenticación con proveedores externos

### Comparativa Rápida

| Criterio | HS256 | RS256 |
|----------|-------|-------|
| Complejidad | Baja | Alta |
| Claves | 1 (secreta) | 2 (pública + privada) |
| Distribución | No necesaria | Requiere compartir pública |
| Performance | Mejor | Menor |
| Caso de uso ideal | Monolito | Ecosistema distribuido |

### Conclusión

Para el alcance actual del proyecto (aplicación monolítica de asignación de ayudantías con chat IA), **HS256 proporciona el balance óptimo entre seguridad y simplicidad**. La implementación es directa, el mantenimiento es mínimo, y el nivel de seguridad es apropiado para el tipo de datos manejados (información académica no sensible).

---

*Documento creado para la Wiki del proyecto - Revisado: Marzo 2026*
