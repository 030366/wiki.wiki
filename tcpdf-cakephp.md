/******* llamar vista pdf para crear archivo pdf ****/////////
if (isset($_POST["pdf"])) {
    $this->set("datos_pdf", $salida);
    $this->render("pdf");
    return;
}