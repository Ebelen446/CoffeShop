## Preguntas de cierre
1. **¿Qué componente administra la variable `energia`? ¿Por qué el hijo no la modifica directamente?**
   El componente padre (`Mascota.razor`) administra la variable `energia`. El hijo (`MascotaPanel.razor`) no la modifica directamente para mantener un flujo de datos claro y desacoplado: el dueño del estado es el padre, y el hijo solo se encarga de mostrar el valor recibido y notificar cuando ocurre una acción del usuario.

2. **¿Por qué en el padre se escribe `AlJugar="RestarEnergia"` y no `AlJugar="RestarEnergia()"`?**
   Porque al escribir `AlJugar="RestarEnergia"` (sin paréntesis) se conecta la referencia del método receptor para que Blazor lo ejecute solo cuando el hijo dispare el evento con `InvokeAsync`. Si se colocaran paréntesis, C# intentaría ejecutar el método inmediatamente durante el renderizado y produciría un error de compilación.

3. **¿Qué tipo de dato viaja del hijo al padre en este ejercicio? ¿Dónde se declara ese tipo?**
   Viaja un dato de tipo entero (`int`), que representa la cantidad de energía que se pierde (en este caso, `1`). Ese tipo se declara en el componente hijo (`MascotaPanel.razor`) en la propiedad `[Parameter] public EventCallback<int> AlJugar { get; set; }`.

4. **Si quisieras que el botón Jugar restara 2 de energía en lugar de 1, ¿qué cambiarías y en qué archivo?**
   En el archivo `MascotaPanel.razor` (el componente hijo), dentro del método `NotificarJuego()`, cambiaría `await AlJugar.InvokeAsync(1);` por `await AlJugar.InvokeAsync(2);`.