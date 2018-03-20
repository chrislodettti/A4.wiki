# Wiki A4: Capa d'abstracció de BBDD del framework

## Realizar connexion a la BD:
$db=DB::getInstance();

## Crear la consulta de usuario:
  $db->query("INSERT INTO users (username, password, roles) VALUES (:nombre, :pass, 2)");
  $db->bind("nombre", "user5");
  $db->bind("pass", "linuxlinux");

## Ejecutar:
$db->execute();

## beginTransaction()
   ### endTransaction();
_commit — Consigna una transacción: _
 public function beginTransaction() {
        return parent::beginTransaction();
    }
  ### cancelTransactio();
_rollBack — Revierte una transacción:_
 public function cancelTransaction(){
        return parent::rollBack();
    }

## lastInsertId:
lastInsertId-Devuelve el ID de la última fila o secuencia insertada 
$usuarioid = $db->lastInsertId();

## debugDumpParams():
  depurar sentències preaparades: 
  public function debugDumpParams(){
        $this->stmt->debugDumpParams();
    }	


