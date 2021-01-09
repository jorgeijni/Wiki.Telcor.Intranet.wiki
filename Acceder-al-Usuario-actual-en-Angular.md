ngOnInit(): void {     
        this.userId = **this.appSession.userId;**
        console.log('El usuario logeado es ' + this.userId);
    }