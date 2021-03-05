# Switch

[Home](Home)

![Switch image](https://user-images.githubusercontent.com/63002560/110090098-30f79e00-7d97-11eb-9f9d-dafe5d18aafe.png)

Simula un microinterruptor. En la actual versión tiene la apariencia de un microinterruptor de tipo deslizante con la palanca cuadrada. Hereda sus propiedades, métodos y eventos de la clase *`UserControl`* y ademas implementa los siguientes:

> #### Propiedades :triangular_ruler:

- **IsON** : Propiedad de tipo *'bool'*. Establece o devuelve el estado del control, *`true`* si el interruptor está en posición ON o *`false`* si el interruptor está en posición OFF. Aparece en la pestaña *Comportamiento* en la ventana de *Propiedades* de Visual Studio.
- **Colored** : Propiedad de tipo *`bool`*. Determina si el control muestra los colores 'BackgroundON' y 'BackgroundOFF' o solamente un fondo gris. ![image](https://user-images.githubusercontent.com/63002560/110089894-f2fa7a00-7d96-11eb-8004-a9242473083b.png)
Aparece en la pestaña *Apariencia* en la ventana de *Propiedades* de Visual Studio.
- **BackgrounON** : Propiedad de tipo *`Color`*. Establece el color del fondo cuando el estado es 'ON' (IsON = true) y la propiedad *`Colored`* es 'true'. Aparece en la pestaña *Apariencia* en la ventana de *Propiedades* de Visual Studio.
- **BackgroundOFF** : Propiedad de tipo *`Color`*. Establece el color del fondo cuando el estado es 'OFF' (IsON = false) y la propiedad *`Colored`* es 'true'. Aparece en la pestaña *Apariencia* en la ventana de *Propiedades* de Visual Studio.
- **ShowLabels** : Propiedad de tipo *`bool`*. Determina si el control muestra los caracteres '1' y '0' indicando el estado del control. ![image](https://user-images.githubusercontent.com/63002560/110089474-76679b80-7d96-11eb-9bb7-19872048e628.png) Aparece en la pestaña *Apariencia* en la ventana de *Propiedades* de Visual Studio.
- **LabelColor** : Propiedad de tipo *`Color`*. Establece el color de las etiqueta '1' y '0' visibles si ShowLabels es 'true'. Aparece en la pestaña *Apariencia* en la ventana de *Propiedades* de Visual Studio.

> #### Eventos :zap:

- **IsONChanged** : Se produce cuando el Switch cambia de estado ON/OFF. El evento es invocado cuando la propiedad *`IsON`* cambia su valor