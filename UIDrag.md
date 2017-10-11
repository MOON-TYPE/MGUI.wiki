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

## Inicializadores

```C#
protected override void Awake(){} // Cargador de UIDrag
```