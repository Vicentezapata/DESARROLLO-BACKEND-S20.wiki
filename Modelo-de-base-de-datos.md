# Database Documentation

## Tables

### 1. `Nosotros`
This table stores information about the company's vision and mission.

| Column   | Type         | Description                     |
|----------|--------------|---------------------------------|
| `id`     | BIGINT       | Primary key.                   |
| `Vision` | VARCHAR(255) | The company's vision.          |
| `Mision` | VARCHAR(255) | The company's mission.         |

---

### 2. `Servicios`
This table stores information about the services offered by the company.

| Column     | Type         | Description                          |
|------------|--------------|--------------------------------------|
| `id`       | BIGINT UNSIGNED | Primary key.                      |
| `Nombre`   | VARCHAR(255) | Name of the service.                |
| `Costo`    | BIGINT       | Cost of the service.                |
| `Duracion` | BIGINT       | Duration of the service (in days).  |
| `Tipo`     | BIGINT       | Type/category of the service.       |

---

### 3. `Ciudades`
This table stores information about the cities where services are available.

| Column   | Type         | Description                     |
|----------|--------------|---------------------------------|
| `id`     | BIGINT UNSIGNED | Primary key.                 |
| `Nombre` | VARCHAR(255) | Name of the city.              |

---

### 4. `ServiciosCiudades`
This table establishes a many-to-many relationship between `Servicios` and `Ciudades`.

| Column       | Type         | Description                                      |
|--------------|--------------|--------------------------------------------------|
| `id`         | BIGINT UNSIGNED | Primary key.                                  |
| `idServicio` | BIGINT UNSIGNED | Foreign key referencing `Servicios(id)`.      |
| `idCiudad`   | BIGINT UNSIGNED | Foreign key referencing `Ciudades(id)`.       |

---

## Relationships

1. **`ServiciosCiudades` → `Servicios`**  
   - Foreign Key: `idServicio`  
   - References: `Servicios(id)`  
   - Description: Links a service to the cities where it is offered.

2. **`ServiciosCiudades` → `Ciudades`**  
   - Foreign Key: `idCiudad`  
   - References: `Ciudades(id)`  
   - Description: Links a city to the services available in it.


![drawSQL-image-export-2025-04-02](https://github.com/user-attachments/assets/88f8a381-3cec-4777-92b9-3478d38df7e9)
