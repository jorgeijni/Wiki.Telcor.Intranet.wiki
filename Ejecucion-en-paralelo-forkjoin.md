
 `   private initialize() {`
        `if (this.initialized) {`
            `return;`
        `}`

        `this.showMainSpinner();`
       `//EJECUTAR EN PARALELO`
        `let allEntitiesObservable = this._dynamicEntityPropertyDefinitionService.getAllEntities();`
        `let allEntitiesHasPropertyObservable = this._dynamicEntityPropertyService.getAllEntitiesHasDynamicProperty();`

        `forkJoin([allEntitiesObservable, allEntitiesHasPropertyObservable])`
            `.subscribe(`
                `([allEntities, allEntitiesHasProperty]) => {`
                    `this.allEntities = allEntities.filter(function (element) {`
                        `return allEntitiesHasProperty.items.map(item => item.entityFullName).indexOf(element) === -1;`
                    `});`
                    `this.hideMainSpinner();`
                    `this.initialized = true;`
                `},`
                `(err) => {`
                    `this.hideMainSpinner();`
                `}`
            `);`
    `}`

**OTRA FORMA DE HACER LO MISMO**

 ` show(tarifasId?: number): void {`
        `const mainJoins = forkJoin([`
            `this._tarifasServiceProxy.getAllMonedaForTableDropdown(),`
            `this._tarifasServiceProxy.getAllFrecuenciaPagoForTableDropdown(),`
            `this._tarifasServiceProxy.getAllRegimenTarifaForTableDropdown()`
        `]).pipe(finalize(() => {`
            `mainJoins.unsubscribe();`
        `}))`
            `.subscribe(([monedas, frecuencias, tarifas]) => {`

                `this.allMonedas = monedas,`
                    `this.allFrecuenciaPagos = frecuencias;`
                `this.allRegimenTarifas = tarifas;`

                `if (!tarifasId) {`
                    `this.tarifas = new CreateOrEditTarifasDto();`
                    `this.tarifas.id = tarifasId;`
                    `this.monedaNombre = '';`
                    `this.frecuenciaPagoDescripcion = '';`
                    `this.regimenTarifaNombre = '';`

                    `this.open();`

                `} else {`
                    `const principal = this._tarifasServiceProxy.getTarifasForEdit(tarifasId)`
                        `.pipe(finalize(() => {`
                            `principal.unsubscribe();`
                        `}))`
                        `.subscribe(result => {`
                            `this.tarifas = result.tarifas;`

                            `this.monedaNombre = result.monedaNombre;`
                            `this.frecuenciaPagoDescripcion = result.frecuenciaPagoDescripcion;`
                            `this.regimenTarifaNombre = result.regimenTarifaNombre;`
                            `this.open();`
                        `});`
                `}`
            `});`
    `}`