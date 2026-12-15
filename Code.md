# Selected source excerpts

[Back to the project](README.md)

These excerpts come from the 2022 team archive. The file and line references identify the original snapshots. Only indentation and trailing whitespace have been normalized. These fragments document prototype behavior and depend on the rest of the application.

## Sign-in

`RENE/validar.php` · lines 35–42

After sign-in, the handler stores the account type, name and ID in the PHP session. The project’s role table uses 2 for regular users and 1 for insurer staff. The two branches send them to different menus.

```php
$_SESSION["tipo_usuario"]= $desc_tipo_usu;
$_SESSION["nombre_usuario"]= $nombre_usuario;
$_SESSION["id_usuario"]= $row1[0];

if ($tipo_usuario == 2)
    header("Location: menuSecundario.php");
else
    header("Location: menuSecundario1.php");
```

## Meal entry

### Layout

`RENE/Recursos2/flex3.css` · lines 11–23

One container lays out the meals from left to right. Each nested container stacks a meal’s heading, inputs and controls. Both archived versions use the same [flex3.css](flex3.css) and [flex.css](flex.css).

```css
.boxFlex2 {
    display: flex;
        margin-bottom: 5px;
        flex-direction: row;
        margin: auto;
}
.boxFlex {
    display: flex;
    margin-bottom: 5px;
    flex-direction: column;
    margin: auto;

}
```

### First version

`RENE(Versión1)/controlAlimentos.php` · lines 56–61

The first two breakfast selectors below show the repeated placeholder in the [original screenshot](meals.png). This version has five selectors and one save button per meal.

```html
 <select name="ID_alimento" class="form-select" required>
   <option disabled selected >Seleccione un alimento</option>
</select>
<select name="ID_alimento" class="form-select" required>
   <option disabled selected >Seleccione un alimento</option>
</select>
```

### Second version

`RENE/controlAlimentos.php` · lines 105–114 and 218

In this version the field name includes the meal and its position. PHP fills the options from a food list. There are three selectors per meal, with a single save button at the end of the form.

```php
<select name="desayuno-alimento-1" class="form-select" required>
	<option value="">Seleccione un alimento</option>
	<?php
	foreach ($array as $id => $alimento) {
	?>
		<option value="<?php echo $id; ?>"><?php echo $alimento; ?></option>
	<?php
	}
	?>
</select>
```

```html
<button type="submit" class="button1">Guardar</button>
```
