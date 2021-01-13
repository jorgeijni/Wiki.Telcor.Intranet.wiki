
    private initialize() {
        if (this.initialized) {
            return;
        }

        this.showMainSpinner();
       //EJECUTAR EN PARALELO
        let allEntitiesObservable = this._dynamicEntityPropertyDefinitionService.getAllEntities();
        let allEntitiesHasPropertyObservable = this._dynamicEntityPropertyService.getAllEntitiesHasDynamicProperty();

        forkJoin([allEntitiesObservable, allEntitiesHasPropertyObservable])
            .subscribe(
                ([allEntities, allEntitiesHasProperty]) => {
                    this.allEntities = allEntities.filter(function (element) {
                        return allEntitiesHasProperty.items.map(item => item.entityFullName).indexOf(element) === -1;
                    });
                    this.hideMainSpinner();
                    this.initialized = true;
                },
                (err) => {
                    this.hideMainSpinner();
                }
            );
    }