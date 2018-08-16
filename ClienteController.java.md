# Versión 1 de las anotaciones del método listarClientes con @RequestMapping:

     @RequestMapping(value = "/listar", method = RequestMethod.GET)
    

# Versión 2 @GetMapping:
      @GetMapping(value = "/listar")

A continuación de la anotación elegida, añadiríamos el método para listar:

    public String listarClientes(Model model) {
            model.addAttribute("titulo", "Listado de clientes");
	        model.addAttribute("clientes", clienteRepository.findAll());
	        return "listarClientes";
    }

* **Model model** --> Se utiliza para pasarle datos a la vista