Делаем расширение темы
Создаем файл `hideCredit.scss`, кидаем его в 

![](https://sun9-7.userapi.com/impg/RwYWQ2JQoZTj9qHKA9msK4wMOl7LBSp62oIAjg/MfZoC9dc8Qs.jpg?size=301x221&quality=96&sign=f2488f9cd333007fb865bceb16f21cad&type=album)

В файле пишем:

```
@mixin hideCredit($primary-stylename: hideCredit) {
    .#{hideCredit} A[title="JavaScript charts"] {
        visibility: hidden;
    }
}
```

Теперь открываем `styles.scss`, и добавляем следующие:
- `@import "../hover/branding/hideCredit";`
- `@include hideCredit;`

Получается примерно такое:
```
@import "hover-defaults";
@import "ru.getmanenko.meteorologicaldata/hover-ext-defaults";
@import "app-components";
@import "ru.getmanenko.meteorologicaldata/hover-ext";
@import "../hover/branding/hideCredit";


.hover {
  // include auto-generated app components SCSS
  @include app_components;

  @include ru_getmanenko_meteorologicaldata-hover-ext;
  @include hideCredit;
}
```

Потом просто добавляем стиль - `stylename="hideCredit"`