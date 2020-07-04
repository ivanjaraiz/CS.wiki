Lo típico, 
tenemos : 

const int RegularAirMail = 1;

const int RegisteredAirMail = 2;

const int Express = 3;

public enum ShippingMethod : byte

{

 RegularAirMail = 1;

 RegisteredAirMail = 2;

 Express = 3;

}

 

¿Cómo usamos el enum?

Para ello podemos hacer lo siguiente. 

var method = ShippingMethod.Express; 


