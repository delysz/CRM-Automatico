# CRM-Automatico
tabla de base de datos con 2 funciones en php para agregar info y extraerla para crear un nuevo cliente

Base de datos

-- Tabla de fuentes (catálogo)
CREATE TABLE tipo_fuente (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL UNIQUE   -- Ej: Facebook, Web, Google
);

-- Tabla de información de contactos
CREATE TABLE info (
    id INT AUTO_INCREMENT PRIMARY KEY,
    tipo_id INT NOT NULL,                -- referencia a tipo_fuente.id
    dato JSON NOT NULL,                  -- solo los datos del contacto en JSON
    fecha_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (tipo_id) REFERENCES tipo_fuente(id)
);



Ejemplo de dato en JSON
{
  "nombre": "Ana Torres",
  "email": "ana.torres@example.com",
  "telefono": "+34 611 222 333",
  "comentario": "Estoy interesada en una reunión",
  "ciudad": "Sevilla"
}
INSERT INTO info (tipo_id, dato)
VALUES (
  1,   -- Facebook
  '{
     "nombre": "Ana Torres",
     "email": "ana.torres@example.com",
     "telefono": "+34 611 222 333",
     "comentario": "Estoy interesada en una reunión",
     "ciudad": "Sevilla"
   }'
);

Función PHP para obtener la info

<?php
function insertarInfo($pdo, $tipo_id, $dato) {
    try {
        // Convertir el array PHP a JSON
        $jsonDato = json_encode($dato, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);
        // Preparar la consulta
        $sql = "INSERT INTO info (tipo_id, dato) VALUES (:tipo_id, :dato)";
        $stmt = $pdo->prepare($sql);
        // Ejecutar con parámetros
        $stmt->execute([
            ':tipo_id' => $tipo_id,
            ':dato' => $jsonDato
        ]);

        return $pdo->lastInsertId(); // devolver el id insertado
    } catch (PDOException $e) {
        echo "Error al insertar: " . $e->getMessage();
        return false;
    }
}

Función PHP para generar nuevos contactosa partir de la info


<?php
/**
 * Genera nuevos contactos a partir de los existentes en la tabla info
 *
 * @param PDO $pdo Conexión PDO
 * @param int $cantidad Número de contactos a generar por cada registro existente
 * @return array IDs de los contactos insertados
 */
function generarContactosDesdeInfo($pdo, $cantidad = 1) {
    try {
        // 1. Leer todos los contactos existentes
        $stmt = $pdo->query("SELECT id, tipo_id, dato FROM info");
        $contactos = $stmt->fetchAll(PDO::FETCH_ASSOC);

        $idsInsertados = [];

        foreach ($contactos as $contacto) {
            $datoOriginal = json_decode($contacto['dato'], true);

            // 2. Generar la cantidad de contactos deseada
            for ($i = 0; $i < $cantidad; $i++) {
                $nuevoDato = $datoOriginal;

                // Opcional: modificar algo para no duplicar exactamente
                // Ejemplo: agregar un sufijo al nombre y al email
                $nuevoDato['nombre'] .= " (copia)";
                if (isset($nuevoDato['email'])) {
                    $emailParts = explode("@", $nuevoDato['email']);
                    $nuevoDato['email'] = $emailParts[0] . "+copia" . rand(1,1000) . "@" . $emailParts[1];
                }

                // 3. Insertar el nuevo contacto
                $id = insertarInfo($pdo, $contacto['tipo_id'], $nuevoDato);
                if ($id !== false) {
                    $idsInsertados[] = $id;
                }
            }
        }

        return $idsInsertados;

    } catch (PDOException $e) {
        echo "Error generando contactos: " . $e->getMessage();
        return [];
    }
}