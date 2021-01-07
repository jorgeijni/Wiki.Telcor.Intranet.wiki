**Código para determinar el nombre del usuario y Id Logeado en Angular.**

    ngOnInit(): void {
        this.show(this._activatedRoute.snapshot.queryParams['id']);
        this.userId = this.appSession.userId;
        this.username = this.appSession.user.userName;
    }


**Algunos códigos de Ayuda que se estaran modificando dentro del sistema**

//Ruta

    urlsRoutes: Map<string, string> = new Map([
        ['LIST', '/app/admin/homologacion/equipoHomologado'],
    ]);  

//Modificacion del encabezado de las paginas no modales

    breadcrumbs: BreadcrumbItem[] = [
        new BreadcrumbItem(this.l('MsgReturnList'), this.urlsRoutes.get('LIST')),
        new BreadcrumbItem(this.l('MsgEdit')),
    ];

//Metodo de redireccionamiento a la lista principal

    goToList() {
        this._router.navigate([this.urlsRoutes.get('LIST')]);
    }
