UIAlwaysOnTop es un componente que se encarga de ayudar a la funcionalidad de [UIUtil](https://github.com/MOON-TYPE/MGUI/wiki/UIUtil).
Su comportamiento reside en que este componente se utiliza para llevar los objetos hacia delante.
Cuando un objeto se esta adelantando, cualquier objeto con este componente se mantendra en la parte superior en el orden especificado.

Esta situada en **Scripts/Componentes**

---

## Constantes


`public const int ModalBoxNivel = 99996;`

`public const int SelectFieldBlockerNivel = 99997;`

`public const int SelectFieldNivel = 99998;`

`public const int TooltipNivel = 99999;`


---

## Variables Privadas

```C#
[SerializeField] private int nivel = 0;	// Nivel
```

---

## Propiedades

```C#
public int Nivel {get; set;} // Obtiene o fija el nivel
```

---

## Funcionalidad

```C#
public int CompareTo(object obj){} // Compara un objeto
```
