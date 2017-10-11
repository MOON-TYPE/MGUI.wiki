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

`Transicion` -> Transicion del panel

`Estado` -> Estado visual del panel

`KeyEscape` -> Tecla de escape del panel

---

## Variables


```C#
[NonSerialized] private readonly TweenRunner<FloatTween> tweenRun; // Controla el Tween
private CanvasGroup canvasGroup; // Canvas group del panel
private Estado estadoInicial = Estado.Ocultado; // Estado inicial del panel
private Estado estadoActual = Estado.Ocultado; // Estado actual del panel
[SerializeField] private UIPanelID panelID = UIPanelID.Ninguno; // Id del panel
[SerializeField] private int panelCustomID = 0; // Custom id del panel
```

---

## Propiedades

```C#
public static int NextCustomIDLibre {get;} // Obtiene el siguiente ID custom no utilizado para un panel
public UIPanelID ID {get; set;} // Obtiene o establece el id del panel
public int CustomID {get; set;} // Obtiene o establece el id custom del panel
```

---

## Inicializadores

```C#
protected virtual void Awake() // Cargador de UIPanel
protected virtual void Start() // Inicializador de UIPanel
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
protected virtual void AplicarEstadoInicial(Estado estado) // Aplica el estado inicial
protected void SetAlphaCanvas(float alpha) // Selecciona el alpha del canvas group
```
