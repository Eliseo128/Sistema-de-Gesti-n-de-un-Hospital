# Sistema-de-Gesti-n-de-un-Hospital
proyecto Hospital

**Grupo 2: Sistema de Gestión de un Hospital**

| Entidad | Atributos | Tipo de Campo |
|---|---|---|
| **Paciente** | id_paciente, nombre, apellido, fecha_nacimiento, genero, direccion, telefono, email, num_seguro_social | INT, VARCHAR(100), VARCHAR(100), DATE, CHAR(1), VARCHAR(255), VARCHAR(20), VARCHAR(100), VARCHAR(20) |
| **Medico** | id_medico, nombre, apellido, especialidad, telefono, email, licencia_medica, salario, fecha_contratacion | INT, VARCHAR(100), VARCHAR(100), VARCHAR(100), VARCHAR(20), VARCHAR(100), VARCHAR(50), DECIMAL(10,2), DATE |
| **Cita** | id_cita, id_paciente, id_medico, fecha_cita, hora_cita, motivo, estado_cita, comentarios | INT, INT, INT, DATE, TIME, TEXT, VARCHAR(50), TEXT |
| **Historial_Medico** | id_historial, id_paciente, fecha_registro, diagnostico, tratamiento, medicamentos, notas, id_medico_tratante | INT, INT, DATETIME, TEXT, TEXT, TEXT, TEXT, INT |
| **Habitacion** | id_habitacion, numero_habitacion, tipo_habitacion, estado_habitacion, costo_diario, capacidad, descripcion | INT, VARCHAR(10), VARCHAR(50), VARCHAR(50), DECIMAL(10,2), INT, TEXT |
| **Internacion** | id_internacion, id_paciente, id_habitacion, fecha_ingreso, fecha_salida, diagnostico_ingreso, costo_total, observaciones | INT, INT, INT, DATETIME, DATETIME, TEXT, DECIMAL(10,2), TEXT |
| **Factura** | id_factura, id_paciente, fecha_emision, total_factura, estado_pago, fecha_vencimiento, id_internacion, id_cita | INT, INT, DATE, DECIMAL(10,2), VARCHAR(50), DATE, INT, INT |

**Relaciones:**
*   Cita (id_paciente) -> Paciente (id_paciente) (Muchos a Uno)
*   Cita (id_medico) -> Medico (id_medico) (Muchos a Uno)
*   Historial_Medico (id_paciente) -> Paciente (id_paciente) (Muchos a Uno)
*   Historial_Medico (id_medico_tratante) -> Medico (id_medico) (Muchos a Uno)
*   Internacion (id_paciente) -> Paciente (id_paciente) (Muchos a Uno)
*   Internacion (id_habitacion) -> Habitacion (id_habitacion) (Muchos a Uno)
*   Factura (id_paciente) -> Paciente (id_paciente) (Muchos a Uno)
*   Factura (id_internacion) -> Internacion (id_internacion) (Uno a Uno o Muchos a Uno)
*   Factura (id_cita) -> Cita (id_cita) (Uno a Uno o Muchos a Uno)

---

## convertir el modelo anterior a models.py y sus tipos de relaciones

Basándome en el modelo de base de datos proporcionado, aquí está el código `models.py` usando Django ORM:

```python
from django.db import models

class Paciente(models.Model):
    GENERO_OPCIONES = [
        ('M', 'Masculino'),
        ('F', 'Femenino'),
        ('O', 'Otro'),
    ]
    
    id_paciente = models.AutoField(primary_key=True)
    nombre = models.CharField(max_length=100)
    apellido = models.CharField(max_length=100)
    fecha_nacimiento = models.DateField()
    genero = models.CharField(max_length=1, choices=GENERO_OPCIONES)
    direccion = models.CharField(max_length=255)
    telefono = models.CharField(max_length=20)
    email = models.EmailField(max_length=100)
    num_seguro_social = models.CharField(max_length=20)
    
    def __str__(self):
        return f"{self.nombre} {self.apellido}"

class Medico(models.Model):
    id_medico = models.AutoField(primary_key=True)
    nombre = models.CharField(max_length=100)
    apellido = models.CharField(max_length=100)
    especialidad = models.CharField(max_length=100)
    telefono = models.CharField(max_length=20)
    email = models.EmailField(max_length=100)
    licencia_medica = models.CharField(max_length=50)
    salario = models.DecimalField(max_digits=10, decimal_places=2)
    fecha_contratacion = models.DateField()
    
    def __str__(self):
        return f"Dr. {self.nombre} {self.apellido} - {self.especialidad}"

class Habitacion(models.Model):
    TIPO_HABITACION = [
        ('individual', 'Individual'),
        ('doble', 'Doble'),
        ('suite', 'Suite'),
        ('uci', 'UCI'),
    ]
    
    ESTADO_HABITACION = [
        ('disponible', 'Disponible'),
        ('ocupada', 'Ocupada'),
        ('mantenimiento', 'En Mantenimiento'),
        ('limpieza', 'En Limpieza'),
    ]
    
    id_habitacion = models.AutoField(primary_key=True)
    numero_habitacion = models.CharField(max_length=10, unique=True)
    tipo_habitacion = models.CharField(max_length=50, choices=TIPO_HABITACION)
    estado_habitacion = models.CharField(max_length=50, choices=ESTADO_HABITACION)
    costo_diario = models.DecimalField(max_digits=10, decimal_places=2)
    capacidad = models.IntegerField()
    descripcion = models.TextField(blank=True, null=True)
    
    def __str__(self):
        return f"Habitación {self.numero_habitacion} - {self.tipo_habitacion}"

class Cita(models.Model):
    ESTADO_CITA = [
        ('programada', 'Programada'),
        ('confirmada', 'Confirmada'),
        ('completada', 'Completada'),
        ('cancelada', 'Cancelada'),
        ('no_asistio', 'No Asistió'),
    ]
    
    id_cita = models.AutoField(primary_key=True)
    id_paciente = models.ForeignKey(Paciente, on_delete=models.CASCADE, related_name='citas')
    id_medico = models.ForeignKey(Medico, on_delete=models.CASCADE, related_name='citas')
    fecha_cita = models.DateField()
    hora_cita = models.TimeField()
    motivo = models.TextField()
    estado_cita = models.CharField(max_length=50, choices=ESTADO_CITA)
    comentarios = models.TextField(blank=True, null=True)
    
    class Meta:
        ordering = ['fecha_cita', 'hora_cita']
    
    def __str__(self):
        return f"Cita {self.id_cita} - {self.id_paciente} con {self.id_medico}"

class HistorialMedico(models.Model):
    id_historial = models.AutoField(primary_key=True)
    id_paciente = models.ForeignKey(Paciente, on_delete=models.CASCADE, related_name='historiales_medicos')
    fecha_registro = models.DateTimeField(auto_now_add=True)
    diagnostico = models.TextField()
    tratamiento = models.TextField()
    medicamentos = models.TextField()
    notas = models.TextField(blank=True, null=True)
    id_medico_tratante = models.ForeignKey(Medico, on_delete=models.CASCADE, related_name='historiales_tratados')
    
    class Meta:
        ordering = ['-fecha_registro']
        verbose_name_plural = "Historiales Médicos"
    
    def __str__(self):
        return f"Historial {self.id_historial} - {self.id_paciente}"

class Internacion(models.Model):
    id_internacion = models.AutoField(primary_key=True)
    id_paciente = models.ForeignKey(Paciente, on_delete=models.CASCADE, related_name='internaciones')
    id_habitacion = models.ForeignKey(Habitacion, on_delete=models.CASCADE, related_name='internaciones')
    fecha_ingreso = models.DateTimeField()
    fecha_salida = models.DateTimeField(blank=True, null=True)
    diagnostico_ingreso = models.TextField()
    costo_total = models.DecimalField(max_digits=10, decimal_places=2, blank=True, null=True)
    observaciones = models.TextField(blank=True, null=True)
    
    class Meta:
        ordering = ['-fecha_ingreso']
        verbose_name_plural = "Internaciones"
    
    def __str__(self):
        return f"Internación {self.id_internacion} - {self.id_paciente}"

class Factura(models.Model):
    ESTADO_PAGO = [
        ('pendiente', 'Pendiente'),
        ('pagado', 'Pagado'),
        ('parcial', 'Pago Parcial'),
        ('vencido', 'Vencido'),
        ('cancelado', 'Cancelado'),
    ]
    
    id_factura = models.AutoField(primary_key=True)
    id_paciente = models.ForeignKey(Paciente, on_delete=models.CASCADE, related_name='facturas')
    fecha_emision = models.DateField(auto_now_add=True)
    total_factura = models.DecimalField(max_digits=10, decimal_places=2)
    estado_pago = models.CharField(max_length=50, choices=ESTADO_PAGO, default='pendiente')
    fecha_vencimiento = models.DateField()
    id_internacion = models.ForeignKey(Internacion, on_delete=models.CASCADE, related_name='facturas', blank=True, null=True)
    id_cita = models.ForeignKey(Cita, on_delete=models.CASCADE, related_name='facturas', blank=True, null=True)
    
    class Meta:
        ordering = ['-fecha_emision']
    
    def __str__(self):
        return f"Factura {self.id_factura} - {self.id_paciente} - ${self.total_factura}"
```

## Explicación de las relaciones implementadas:

### Relaciones Uno-a-Muchos (ForeignKey):
1. **Cita → Paciente y Medico**: Una cita pertenece a un paciente y un médico
2. **HistorialMedico → Paciente y Medico**: Un historial pertenece a un paciente y tiene un médico tratante
3. **Internacion → Paciente y Habitacion**: Una internación pertenece a un paciente y una habitación
4. **Factura → Paciente, Internacion y Cita**: Una factura pertenece a un paciente y puede estar relacionada con una internación y/o cita

### Características implementadas:

1. **Primary Keys**: Todas las entidades usan `AutoField` como clave primaria
2. **Validaciones**: Uso de `choices` para campos con opciones predefinidas
3. **Relaciones**: Uso de `related_name` para acceder a las relaciones inversas
4. **Metadatos**: `ordering` y `verbose_name_plural` en las clases Meta
5. **Campos opcionales**: Uso de `blank=True, null=True` para campos no obligatorios
6. **Métodos `__str__`**: Para representación legible de los objetos

### Relaciones inversas disponibles:
- `paciente.citas` - Todas las citas de un paciente
- `paciente.historiales_medicos` - Historial médico del paciente
- `paciente.internaciones` - Internaciones del paciente
- `paciente.facturas` - Facturas del paciente
- `medico.citas` - Citas del médico
- `medico.historiales_tratados` - Historiales donde el médico fue tratante
- `habitacion.internaciones` - Internaciones en una habitación

Este modelo está listo para usar con Django y sigue las mejores prácticas del framework.

## convertir modelo a sql
Aquí está el código SQL equivalente para el modelo Django, compatible con MySQL/MariaDB:

```sql
-- Crear la base de datos
CREATE DATABASE hospital_management;
USE hospital_management;

-- Tabla Paciente
CREATE TABLE Paciente (
    id_paciente INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellido VARCHAR(100) NOT NULL,
    fecha_nacimiento DATE NOT NULL,
    genero CHAR(1) NOT NULL CHECK (genero IN ('M', 'F', 'O')),
    direccion VARCHAR(255) NOT NULL,
    telefono VARCHAR(20) NOT NULL,
    email VARCHAR(100) NOT NULL,
    num_seguro_social VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Tabla Medico
CREATE TABLE Medico (
    id_medico INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellido VARCHAR(100) NOT NULL,
    especialidad VARCHAR(100) NOT NULL,
    telefono VARCHAR(20) NOT NULL,
    email VARCHAR(100) NOT NULL,
    licencia_medica VARCHAR(50) NOT NULL UNIQUE,
    salario DECIMAL(10,2) NOT NULL,
    fecha_contratacion DATE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Tabla Habitacion
CREATE TABLE Habitacion (
    id_habitacion INT AUTO_INCREMENT PRIMARY KEY,
    numero_habitacion VARCHAR(10) NOT NULL UNIQUE,
    tipo_habitacion VARCHAR(50) NOT NULL CHECK (tipo_habitacion IN ('individual', 'doble', 'suite', 'uci')),
    estado_habitacion VARCHAR(50) NOT NULL CHECK (estado_habitacion IN ('disponible', 'ocupada', 'mantenimiento', 'limpieza')),
    costo_diario DECIMAL(10,2) NOT NULL,
    capacidad INT NOT NULL,
    descripcion TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Tabla Cita
CREATE TABLE Cita (
    id_cita INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    id_medico INT NOT NULL,
    fecha_cita DATE NOT NULL,
    hora_cita TIME NOT NULL,
    motivo TEXT NOT NULL,
    estado_cita VARCHAR(50) NOT NULL CHECK (estado_cita IN ('programada', 'confirmada', 'completada', 'cancelada', 'no_asistio')),
    comentarios TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (id_paciente) REFERENCES Paciente(id_paciente) ON DELETE CASCADE,
    FOREIGN KEY (id_medico) REFERENCES Medico(id_medico) ON DELETE CASCADE,
    INDEX idx_fecha_hora (fecha_cita, hora_cita),
    INDEX idx_paciente (id_paciente),
    INDEX idx_medico (id_medico)
);

-- Tabla Historial_Medico
CREATE TABLE Historial_Medico (
    id_historial INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    fecha_registro DATETIME DEFAULT CURRENT_TIMESTAMP,
    diagnostico TEXT NOT NULL,
    tratamiento TEXT NOT NULL,
    medicamentos TEXT NOT NULL,
    notas TEXT,
    id_medico_tratante INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (id_paciente) REFERENCES Paciente(id_paciente) ON DELETE CASCADE,
    FOREIGN KEY (id_medico_tratante) REFERENCES Medico(id_medico) ON DELETE CASCADE,
    INDEX idx_paciente (id_paciente),
    INDEX idx_medico (id_medico_tratante),
    INDEX idx_fecha_registro (fecha_registro)
);

-- Tabla Internacion
CREATE TABLE Internacion (
    id_internacion INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    id_habitacion INT NOT NULL,
    fecha_ingreso DATETIME NOT NULL,
    fecha_salida DATETIME NULL,
    diagnostico_ingreso TEXT NOT NULL,
    costo_total DECIMAL(10,2) NULL,
    observaciones TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (id_paciente) REFERENCES Paciente(id_paciente) ON DELETE CASCADE,
    FOREIGN KEY (id_habitacion) REFERENCES Habitacion(id_habitacion) ON DELETE CASCADE,
    INDEX idx_paciente (id_paciente),
    INDEX idx_habitacion (id_habitacion),
    INDEX idx_fecha_ingreso (fecha_ingreso),
    INDEX idx_fecha_salida (fecha_salida)
);

-- Tabla Factura
CREATE TABLE Factura (
    id_factura INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    fecha_emision DATE DEFAULT (CURRENT_DATE),
    total_factura DECIMAL(10,2) NOT NULL,
    estado_pago VARCHAR(50) NOT NULL DEFAULT 'pendiente' CHECK (estado_pago IN ('pendiente', 'pagado', 'parcial', 'vencido', 'cancelado')),
    fecha_vencimiento DATE NOT NULL,
    id_internacion INT NULL,
    id_cita INT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (id_paciente) REFERENCES Paciente(id_paciente) ON DELETE CASCADE,
    FOREIGN KEY (id_internacion) REFERENCES Internacion(id_internacion) ON DELETE CASCADE,
    FOREIGN KEY (id_cita) REFERENCES Cita(id_cita) ON DELETE CASCADE,
    INDEX idx_paciente (id_paciente),
    INDEX idx_fecha_emision (fecha_emision),
    INDEX idx_estado_pago (estado_pago),
    INDEX idx_internacion (id_internacion),
    INDEX idx_cita (id_cita)
);

-- Índices adicionales para mejorar el rendimiento
CREATE INDEX idx_paciente_nombre_apellido ON Paciente(nombre, apellido);
CREATE INDEX idx_medico_nombre_apellido ON Medico(nombre, apellido);
CREATE INDEX idx_medico_especialidad ON Medico(especialidad);
CREATE INDEX idx_habitacion_estado ON Habitacion(estado_habitacion);
CREATE INDEX idx_habitacion_tipo ON Habitacion(tipo_habitacion);
CREATE INDEX idx_cita_estado ON Cita(estado_cita);
CREATE INDEX idx_factura_vencimiento ON Factura(fecha_vencimiento);

-- Insertar datos de ejemplo
INSERT INTO Paciente (nombre, apellido, fecha_nacimiento, genero, direccion, telefono, email, num_seguro_social) VALUES
('Juan', 'Pérez', '1985-03-15', 'M', 'Calle Principal 123', '+1234567890', 'juan.perez@email.com', 'SSN123456789'),
('María', 'Gómez', '1990-07-22', 'F', 'Avenida Central 456', '+0987654321', 'maria.gomez@email.com', 'SSN987654321');

INSERT INTO Medico (nombre, apellido, especialidad, telefono, email, licencia_medica, salario, fecha_contratacion) VALUES
('Carlos', 'Rodríguez', 'Cardiología', '+1122334455', 'carlos.rodriguez@hospital.com', 'LM123456', 75000.00, '2020-01-15'),
('Ana', 'López', 'Pediatría', '+5566778899', 'ana.lopez@hospital.com', 'LM654321', 68000.00, '2019-03-20');

INSERT INTO Habitacion (numero_habitacion, tipo_habitacion, estado_habitacion, costo_diario, capacidad, descripcion) VALUES
('101', 'individual', 'disponible', 150.00, 1, 'Habitación individual con baño privado'),
('102', 'doble', 'disponible', 200.00, 2, 'Habitación doble para dos pacientes');

-- Consultas útiles para verificar la estructura
SHOW TABLES;

DESCRIBE Paciente;
DESCRIBE Medico;
DESCRIBE Cita;
DESCRIBE Historial_Medico;
DESCRIBE Habitacion;
DESCRIBE Internacion;
DESCRIBE Factura;
```

## Características implementadas en el SQL:

### 1. **Tipos de datos equivalentes:**
- `AutoField` → `AUTO_INCREMENT`
- `CharField` → `VARCHAR`
- `DateField` → `DATE`
- `DateTimeField` → `DATETIME`
- `DecimalField` → `DECIMAL`
- `TextField` → `TEXT`
- `EmailField` → `VARCHAR` (con validación por aplicación)

### 2. **Restricciones y validaciones:**
- `CHECK` constraints para campos con opciones predefinidas
- `UNIQUE` para campos únicos
- `NOT NULL` para campos obligatorios
- `DEFAULT` values para campos automáticos

### 3. **Relaciones foreign key:**
- `ON DELETE CASCADE` para eliminar registros relacionados
- Índices en todas las claves foráneas para mejor rendimiento

### 4. **Características adicionales:**
- Campos `created_at` y `updated_at` para auditoría
- Índices compuestos para consultas frecuentes
- Datos de ejemplo para testing

### 5. **Índices optimizados:**
- Índices en campos de búsqueda frecuente
- Índices compuestos para consultas por fecha
- Índices en campos de estado para filtros rápidos

Este script SQL crea una base de datos completa y normalizada para el sistema de gestión hospitalaria, manteniendo todas las relaciones y restricciones del modelo Django original.

## [dbdesigner](https://erd.dbdesigner.net/)
<img width="647" height="632" alt="image" src="https://github.com/user-attachments/assets/38149ab4-94aa-451e-8e3a-399bb5ece810" />

