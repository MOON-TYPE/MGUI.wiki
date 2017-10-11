# UIPanel

UIPanel es un controlador del panel de la UI. Con el se puede organizar dentro varios grupos de controladores. Hace la función de control maestro para cada sección de la GUI.

---

Este control tiene referencias ->

```
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.Events;
using UnityEngine.EventSystems;
using System;
using System.Collections;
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
```

---

## Inicializadores

```C#
protected virtual void Awake() // Cargador de UIPanel
protected virtual void Start() // Inicializador de UIPanel
protected virtual void OnValidate() // Cuando termina de carga el script o se cambia un valor en el inspector
```

---

## API

```C#
public static List<UIPanel> GetPaneles() // Obtener todos los paneles de la escena (Incluyendo inactivos)
```

---

## Interno

```C#
protected UIPanel() // Llamada por Unity antes de la deserializacion, no debe ser llamado.
protected virtual void AplicarEstadoInicial(EstadoPanel estado) // Aplica el estado inicial
protected void SetAlphaCanvas(float alpha) // Selecciona el alpha del canvas group
```

---

## Funcionalidad

```C#
public static int SortIDPanel(UIPanel panel, UIPanel panelSiguiente) // Ordena por id
```