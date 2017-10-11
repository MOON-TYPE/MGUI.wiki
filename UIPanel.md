# UIPanel

UIPanel es un controlador del panel de la UI. Con el se puede organizar dentro varios grupos de controladores. Hace la función de control maestro para cada sección de la GUI.

Situado en **Scripts/Panel**

<p align="center"><img src="https://github.com/MOON-TYPE/MGUI/blob/master/res/img/PanelconOdin.gif?raw=true"></p>
---

Este control tiene referencias ->

```
using UnityEngine;
using UnityEngine.Events;
using UnityEngine.EventSystems;
using System;
using System.Collections.Generic;
using MoonAntonio.Tweens;
```

Hereda de ->

* MonoBehaviour

* IEventSystemHandler

* ISelectHandler

* IPointerDownHandler

---

## Enums

`TransicionPanel` -> Transicion del panel

`EstadoPanel` -> Estado visual del panel

`KeyEscapePanel` -> Tecla de escape del panel

---

## Variables

```C#
protected bool isFocus = false;	// Determina si el panel tiene el foco
protected static UIPanel focusPanel; // Foco del panel
[NonSerialized] private readonly TweenRunner<FloatTween> tweenRun; // Controla el Tween
private CanvasGroup canvasGroup; // Canvas group del panel
private EstadoPanel estadoInicial = EstadoPanel.Ocultado; // Estado inicial del panel
private EstadoPanel estadoActual = EstadoPanel.Ocultado; // Estado actual del panel
[SerializeField] private KeyEscapePanel keyEscape = KeyEscapePanel.Ocultar; // Tecla de escape
[SerializeField] private UIPanelID panelID = UIPanelID.Ninguno; // Id del panel
[SerializeField] private int panelCustomID = 0; // Custom id del panel
[SerializeField] private TransicionPanel transicion = TransicionPanel.Instantanea; // Transicion del panel
[SerializeField] private TweenEasing tipoTransicion = TweenEasing.InOutQuint; // Tipo de transicion
[SerializeField] private float duracionTransicion = 0.1f; // Duracion de la transicion del panel
```

---

## Propiedades

```C#
public static int NextCustomIDLibre {get;} // Obtiene el siguiente ID custom no utilizado para un panel
public UIPanelID ID {get; set;} // Obtiene o establece el id del panel
public int CustomID {get; set;} // Obtiene o establece el id custom del panel
public KeyEscapePanel KeyEscape {get; set;} // Obtiene o establece la tecla de escape
public TransicionPanel Transicion {get; set;} // Obtiene o establece la transicion
public TweenEasing TipoTransicion {get; set;} // Obtiene o establece el tipo de transicion del panel
public float DuracionTransicion {get; set;} // Obtiene o establece la duracion de la transicion
public bool IsVisible {get;} // Obtiene un valor que indica si este panel es visible
public bool IsOpen {get;} // Obtiene un valor que indica si este panel se esta mostrando
public bool IsFocus {get;} // Obtiene un valor que indica si esta instancia esta enfocada
public static UIPanel FocoPanel {get; set;} // Obtiene o establece el foco del panel
```

---

## Eventos

```C#
[Serializable] public class TransicionInitEvent : UnityEvent<UIPanel, EstadoPanel, bool> { }
[Serializable] public class TransicionCompletadoEvent : UnityEvent<UIPanel, EstadoPanel> { }
public TransicionInitEvent OnTransicionInit = new TransicionInitEvent(); // Cuando la transicion se inicial
public TransicionCompletadoEvent OnTransicionCompletada = new TransicionCompletadoEvent(); // Cuando la transicion se termina
```

---

## Inicializadores

```C#
protected virtual void Awake(){} // Cargador de UIPanel
protected virtual void Start(){} // Inicializador de UIPanel
protected virtual void OnValidate(){} // Cuando termina de carga el script o se cambia un valor en el inspector
```

---

## API

```C#
public static List<UIPanel> GetPaneles(){} // Obtener todos los paneles de la escena (Incluyendo inactivos)
public virtual void Mostrar(){} // Muestra el panel
public virtual void Mostrar(bool instantaneo){} // Muestra el panel
public virtual void Ocultar(){} // Oculta el panel
public virtual void Ocultar(bool instantaneo){} // Oculta el panel
public void InitAlphaTween(float value, float duracion, bool ignorarTimeScale){} // Inicia el tween del alpha
public virtual void Focus(){} // Da el foco al panel
public void PanelAlFrente(){} // Coloca el panel al frente
public virtual void Toggle(){} // Toggle del panel Mostrar/Ocultar
```

---

## Interno

```C#
protected UIPanel(){} // Llamada por Unity antes de la deserializacion, no debe ser llamado.
protected virtual void AplicarEstadoInicial(EstadoPanel estado){} // Aplica el estado inicial
protected void SetAlphaCanvas(float alpha){} // Selecciona el alpha del canvas group
protected virtual void TransicionNuevoEstado(EstadoPanel estado, bool instantaneo){} // Cambia el estado con una transicion
protected virtual void OnTweenCompletado(){} // Cuando el tween se completa
protected virtual bool IsActive(){} // Determina si el panel esta activo
public virtual void OnSelect(BaseEventData eventData){} // Cuando se selecciona
public virtual void OnPointerDown(PointerEventData eventData){} // Cuando se baja el puntero
```

---

## Funcionalidad

```C#
public static int SortIDPanel(UIPanel panel, UIPanel panelSiguiente){} // Ordena por id
public static UIPanel GetPanel(UIPanelID id){} // Obtiene el panel con el ID dado
public static UIPanel GetPanelByCustomID(int customId){} // Obtiene el panel con el custom ID proporcionado
protected static void GetFocus(UIPanel panel){} // Obtiene el focus
public static void FocusPanel(UIPanelID id){} // Foco en el panel con el ID dado
```