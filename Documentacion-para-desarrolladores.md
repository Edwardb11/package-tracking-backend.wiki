El backend de este proyecto es MySql y NodeJs usando el Framework ExpressJs

**Tecnologías:**

* Node(Backend).
* Express(Framework).
* Git and GitHub (Version Control).
* JSON Web Tokens(JWT Auth).
* Sequelize ORM (Consultas SQL).
* MySQL (Gestor de base de datos).
* Bcryptjs (Encriptar datos).

## Rutas necesarias 

@Get
```bash
Obtener paquetes por usuario
Obtener todos los paquetes
Obtener los estados de los paquetes 
Obtener roles
Obtener estados
Obtener pago
Obtener tracking
Obtener ultimo estado
Obtener resumen para grafico
Obtener pendiente de envio
Obtener pendiente de pago
Obtener enviados
Obtener factura
Obtener transacciones
Obtener Token

```

@Post
```bash
Registrar paquetes por usuario
Guardar usuario final
Iniciar session
Agregar roles
Agregar transaccion
Registrar cliente
Registrar personal (En la página Administrativa)
Actualizar el estado del paquete (administrativo)

```
 
@Put
```bash
Actualizar el precio de los paquetes (administrativo)
Actualizar el estado de los empleado a inactivo
```


@Delete
```bash
Eliminar personal
Eliminar roles
Eliminar token
```

## Ejecutar localmente

1. Clona el proyecto.

```bash
git clone https://github.com/Edwardb11/package-tracking-backend
```

2. Ir al directorio del proyecto.
```bash
   cd package-tracking-backend
```
3. Instalar dependencias.

  ```bash
 npm install
```
4. Configure su archivo ```.env``` usando ```.env.example``` como referencia.
Para ejecutar este proyecto, deberá agregar las siguientes variables de entorno a su archivo ```.env```.

```bash
Archivo: .env
ACCESS_TOKEN_SECRET = jsfgfjguwrg8783wgbjs849h2fu3cnsvh8wyr8fhwfvi2g225
REFRESH_TOKEN_SECRET = 825y8i3hnfjmsbv7gwajbl7fobqrjfvbs7gbfj2q3bgh8f42
PORT = 5000
MYSQLHOST = containers-us-west-49.railway.app
MYSQLUSER = root
MYSQLPASSWORD = B8DWKu6xUy2fAaAPXc2P
MYSQLDATABASE = railway
MYSQLPORT = 6787
ORIGIN = https://package-tracking-frontend.vercel.app


```

5. Inicie el servidor de nodos.
```bash
npm start
```
6. Abra el servidor de desarrollo en ```http://localhost:5000```


## Modelo entidad-relación

<img width="931" alt="image" src="https://user-images.githubusercontent.com/37183622/188505571-b7a6882b-70e9-4d34-8118-4ab5e5b77fc4.png">

## Diagrama de flujo de datos
<img width="1352" alt="image" src="https://user-images.githubusercontent.com/37183622/188506403-bf3ebc52-5647-4680-86dc-33be38748e53.png">


## Base de Datos

Mysql
***
 
```bash
-- -----------------------------------------------------
-- Schema sistema_paqueteriaV1
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema sistema_paqueteriaV1
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `sistema_paqueteriaV1` DEFAULT CHARACTER SET utf8 ;
USE `sistema_paqueteriaV1` ;
```

## Tablas 

```bash

-- -----------------------------------------------------
-- Table `sistema_paqueteriaV1`.`usuario_finales`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sistema_paqueteriaV1`.`usuario_finales` (
  `id_usuario_final` INT NOT NULL AUTO_INCREMENT,
  `nombres` VARCHAR(50) NOT NULL,
  `apellidos` VARCHAR(50) NOT NULL,
  `sexo` VARCHAR(20) NOT NULL,
  `celular` VARCHAR(50) NOT NULL,
  `ubicacion` VARCHAR(90) NOT NULL,
  `creado` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `actualizado` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id_usuario_final`));


-- -----------------------------------------------------
-- Table `sistema_paqueteriaV1`.`cliente`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sistema_paqueteriaV1`.`cliente` (
  `id_cliente` INT NOT NULL AUTO_INCREMENT,
  `nombres` VARCHAR(50) NOT NULL,
  `apellidos` VARCHAR(50) NOT NULL,
  `sexo` VARCHAR(50) NOT NULL,
  `celular` VARCHAR(50) NOT NULL,
  `correo_electronico` VARCHAR(90) NOT NULL,
  `contraseña` VARCHAR(100) NOT NULL,
  `creado` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `actualizado` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id_cliente`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `sistema_paqueteriaV1`.`paquete`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sistema_paqueteriaV1`.`paquete` (
  `id_paquete` VARCHAR(30) NOT NULL,
  `id_usuario_final` INT NOT NULL,
  `id_cliente` INT NOT NULL,
  `nombre` VARCHAR(30) NOT NULL,
  `peso` VARCHAR(30) NOT NULL,
  `cantidad` INT NOT NULL,
  `costo` INT NULL,
  `creado` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `actualizado` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id_paquete`, `id_usuario_final`, `id_cliente`),
  CONSTRAINT `fk_paquetes_usuario_final1`
    FOREIGN KEY (`id_usuario_final`)
    REFERENCES `sistema_paqueteriaV1`.`usuario_finales` (`id_usuario_final`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_paquetes_clientes1`
    FOREIGN KEY (`id_cliente`)
    REFERENCES `sistema_paqueteriaV1`.`cliente` (`id_cliente`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `sistema_paqueteriaV1`.`personal`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sistema_paqueteriaV1`.`personal` (
  `id_personal` INT NOT NULL AUTO_INCREMENT,
  `nombres` VARCHAR(30) NOT NULL,
  `apellidos` VARCHAR(30) NOT NULL,
  `sexo` VARCHAR(30) NOT NULL,
  `niveles_estudios` VARCHAR(30) NOT NULL,
  `correo_electronico` VARCHAR(90) NOT NULL,
  `contraseña` VARCHAR(100) NOT NULL,
  `creado` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `actualizado` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id_personal`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `sistema_paqueteriaV1`.`estados`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sistema_paqueteriaV1`.`estados` (
  `id_estado` INT NOT NULL AUTO_INCREMENT,
  `nombre` VARCHAR(30) NOT NULL,
  PRIMARY KEY (`id_estado`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `sistema_paqueteriaV1`.`roles`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sistema_paqueteriaV1`.`roles` (
  `id_roles` INT NOT NULL AUTO_INCREMENT,
  `nombre` VARCHAR(30) NOT NULL,
  PRIMARY KEY (`id_roles`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `sistema_paqueteriaV1`.`personal_roles`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sistema_paqueteriaV1`.`personal_roles` (
  `id_personal` INT NOT NULL,
  `id_roles` INT NOT NULL,
  `creado` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `actiualizado` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id_personal`, `id_roles`),
  CONSTRAINT `fk_personal_has_roles_personal1`
    FOREIGN KEY (`id_personal`)
    REFERENCES `sistema_paqueteriaV1`.`personal` (`id_personal`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_personal_has_roles_roles1`
    FOREIGN KEY (`id_roles`)
    REFERENCES `sistema_paqueteriaV1`.`roles` (`id_roles`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `sistema_paqueteriaV1`.`paquetes_estados`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sistema_paqueteriaV1`.`paquetes_estados` (
  `paquetes_id_paquetes` VARCHAR(30) NOT NULL,
  `estados_id_estado` INT NOT NULL,
  `personal_id_personal` INT NOT NULL,
  `creado` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `actualizado` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`paquetes_id_paquetes`, `estados_id_estado`, `personal_id_personal`),
  CONSTRAINT `fk_paquetes_has_estados_paquetes1`
    FOREIGN KEY (`paquetes_id_paquetes`)
    REFERENCES `sistema_paqueteriaV1`.`paquete` (`id_paquete`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_paquetes_has_estados_estados1`
    FOREIGN KEY (`estados_id_estado`)
    REFERENCES `sistema_paqueteriaV1`.`estados` (`id_estado`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_paquetes_estados_personal1`
    FOREIGN KEY (`personal_id_personal`)
    REFERENCES `sistema_paqueteriaV1`.`personal` (`id_personal`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;

```
