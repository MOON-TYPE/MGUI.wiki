UIDrag es un control para arrastras un objeto o una serie de objetos de la interfaz.

Situado en **Scripts/Componentes**

<p align="center"><></p>

---

```
using System;
using UnityEngine;
using UnityEngine.Events;
using UnityEngine.UI;
using UnityEngine.EventSystems;
```

Hereda de ->

* UIBehaviour

* IEventSystemHandler

* IBeginDragHandler

* IDragHandler

* IEndDragHandler

---

## Variables Publicas

```C#
public RectTransform target; // Objetivo del arrastre
```

---

## Variables Privadas

```C#
private Canvas canvas; // Canvas de la escena
private RectTransform canvasRectTransform; // Canvas del Rect Transform
private Vector2 velocidad;{} // Velocidad actual del objeto
```

---

## Eventos

```C#
[Serializable] public class DragInitEvent : UnityEvent<BaseEventData> { }
[Serializable] public class DragCompletadoEvent : UnityEvent<BaseEventData> { }
[Serializable] public class DragEvent : UnityEvent<BaseEventData> { }
```

---

## Inicializadores

```C#
protected override void Awake(){} // Cargador de UIDrag
```

---

## API

```C#
public void StopMovimiento(){} // Detiene la inercia
public override bool IsActive(){} // Determina si el objeto esta activo
```

---

## Metodos Internos

```C#
protected override void OnTransformParentChanged(){} // Cuando se cambia el transform del padre
```

