# Si el frontend lanza un error desconocido que se producte en el servidor los pasos a seguir son los siguientes

1. Ponemos un punto de interrupcion en el proyecto Host , en la clase ExceptionBusHandler.cs asi podemos obtener mas informacion del error.
2. Revisamos que en el IntranetDbContext esta registrada como Dbset la entidad que esta con problemas en el EntityFrameworkCore
`   public virtual DbSet<Factura> Factura { get; set; }`
3. Revisamos que los Mapper esten registrados en el Application en la clase raiz llamada CustomDtoMapper, esta clase mapea todos los objetos dtos.
`   configuration.CreateMap<CreateOrEditFacturaDto, Factura>().ReverseMap();
    configuration.CreateMap<FacturaDto, Factura>().ReverseMap();
 `
4. Si todo eso esta correcto la ultima parte a revisar es el service-proxy.module, que estan en la carpeta shared de angular