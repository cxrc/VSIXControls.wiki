## Led

[Home](Home)

![image](https://user-images.githubusercontent.com/63002560/110090455-9b104300-7d97-11eb-8e06-95eaef4a12a2.png)

Simula un diodo LED de los que se utilizan como pilotos. Se puede cambiar el color cuando está encendido y cuando está apagado y puede ser redondo o rectangular. Hereda sus propiedades, métodos y eventos de la clase *`UserControl`* y ademas implementa los siguientes:

> #### Propiedades :triangular_ruler:

- **IsON** : Propiedad de tipo *`bool`*. Estado del LED encendido (IsON = true) o apagado (IsON = False). Aparece en la pestaña *Comportamiento* en la ventana de *Propiedades* de Visual Studio.
- **Appearance** : Propiedad de tipo *`Appearances`* que puede tomar los valores *`Round`* o *`Square`*. Establece la 'forma' del control: redondo o cuadrado. Aparece en la pestaña *Apariencia* en la ventana de *Propiedades* de Visual Studio.
- **LedColorON** : Propiedad de tipo *`Color`*. Establece el color del Led cuando el estado es 'Encendido' (IsON = true). Aparece en la pestaña *Apariencia* en la ventana de *Propiedades* de Visual Studio.
- **LedColorOFF** : Propiedad de tipo *`Color`*. Establece el color del Led cuando el estado es 'Apagado' (IsON = false). Aparece en la pestaña *Apariencia* en la ventana de *Propiedades* de Visual Studio.
