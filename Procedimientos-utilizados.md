**Código para determinar el nombre del usuario y Id Logeado en Angular.**

    ngOnInit(): void {
        this.show(this._activatedRoute.snapshot.queryParams['id']);
        this.userId = this.appSession.userId;
        this.username = this.appSession.user.userName;
    }


**Algunos códigos de Ayuda que se estaran modificando dentro del sistema**

_**Ruta**_

    urlsRoutes: Map<string, string> = new Map([
        ['LIST', '/app/admin/homologacion/equipoHomologado'],
    ]);  

**Modificacion del encabezado de las paginas no modales**

    breadcrumbs: BreadcrumbItem[] = [
        new BreadcrumbItem(this.l('MsgReturnList'), this.urlsRoutes.get('LIST')),
        new BreadcrumbItem(this.l('MsgEdit')),
    ];

**Metodo de redireccionamiento a la lista principal**

    goToList() {
        this._router.navigate([this.urlsRoutes.get('LIST')]);
    }

**Definición de permisos desde .Net Core y consumo de permiso desde Angular**

_**.Net Core**_

    var userManagement = administration.CreateChildPermission("Pages_Administration_Certificado");
       userManagement.CreateChildPermission("Pages_Administration_Certificado_Approve");

_**Angular**_
   
    abp.auth.isGranted('Pages_Administration_Certificado_Approve');