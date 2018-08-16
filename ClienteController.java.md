# Versiones para peticiones GET (Para listar)

### Versión 1 de las anotaciones con @RequestMapping:

     @RequestMapping(value = "/listar", method = RequestMethod.GET)

Por defecto, si se omite el atributo method, el tipo de petición será GET, de forma que la anotación anterior quedaría de la siguiente manera:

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

* **Model model** --> Se utiliza para pasarle datos a la vista