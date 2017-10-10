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


---

## Variables

Controla el Tween
```C#
[NonSerialized] private readonly TweenRunner<FloatTween> tweenRun
``` 

---

## Metodos Privados
