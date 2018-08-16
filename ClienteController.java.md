# Versiones para peticiones GET (Para listar)

### Versión 1 de las anotaciones con @RequestMapping:

     @RequestMapping(value = "/listar", method = RequestMethod.GET)

El atributo **method = RequestMethod.GET** es opcional cuando la petición es GET, de forma que la anotación anterior quedaría de la siguiente manera:

     @RequestMapping(value = "/listar")
    
Pudiéndola simplificar aún más así:

     @RequestMapping("/listar")

### Versión 2 con @GetMapping:
      @GetMapping(value = "/listar")

Podemos omitir el atributo _value_:

      @GetMapping("/listar")

A continuación de la anotación elegida, añadiríamos el método para listar:

    public String listarClientes(Model model) {
            model.addAttribute("titulo", "Listado de clientes");
	        model.addAttribute("clientes", clienteRepository.findAll());
	        return "listarClientes";
    }

# Versiones para pasar el modelo a los métodos get:

### Ejemplo 1 utilizando la clase Model:

	@GetMapping("/form")
	public String mostrarFormInsert(Model model) {
		Cliente c = new Cliente();
		model.addAttribute("cliente", c);
		model.addAttribute("titulo", "Listado de Clientes");
		return "form"; //nombre de la vista
	}

### Ejemplo 2 utilizando la interfaz Map:

	@RequestMapping(value = "/form")
	public String mostrarFormInsert(Map<String, Object> model) {
		Cliente c = new Cliente();
		model.put("cliente", c);
		model.put("titulo", "Listado de Clientes");
		return "form";
	}
