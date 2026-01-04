<?php
class model{
    private $host="localhost";
    private $user="root";
    private $pwd="";
    private $dbname="php";
    private $com;
    public function __construct() {
        try {
            $this->conn = new PDO("musql:host=localhost;dbname=php",$this->user,$this->pwd);
        } catch (exception $e){
            echo "connexion echouee".$e->getmessage();
        }
    }
    public function enregistre(){
        if(isset($_POST["connexion"])){
            $username=$_POST["user"];
            $pwd=$_POST["pwd"];
            $connexion=$this->prepare("SELECT * FROM users where user=? and pwd=?");
            $connexion->execute(array($username,$pwd));
            $comptage=$connexion->rowcount();
            if ($comptage>0){
                echo "<script>alert('la connexion a reussie');</script>";
                header("location:model/crud.php");
            }
            else{echo "<script>alert('erreur de connexion');</script>";
            }
        }
    }
}
public function enregistre() 
