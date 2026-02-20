# API Product Search — Документация

**Base URL:** `https://main.nointerest.ru`
**API Version:** v0.1
**Формат данных:** JSON
**Все запросы:** `POST`, `Content-Type: application/json`

---

## POST /api/products/search

Поиск товаров по текстовому запросу с фильтрацией, сортировкой и пагинацией.

### Request

```
POST /api/products/search
Content-Type: application/json
```

#### Body

```json
{
  "filters": {
    "search_string": "string (обязательное, мин. 2 символа)",
    "subscription_exists": "unknown | true | false",
    "show_whishlist": "unknown | true | false",
    "only_featured": "unknown | true | false",
    "only_new": "unknown | true | false",
    "with_discount": "unknown | true | false",
    "ordering": "string"
  },
  "paginate": {
    "page": 1,
    "pp_items": 15
  }
}
```

#### Параметры filters

| Поле | Тип | Обязательное | Описание |
|------|-----|:------------:|----------|
| `search_string` | string | Да | Текст поиска. Минимум 2 символа. |
| `subscription_exists` | string | Нет | Фильтр по подпискам пользователя. Значения: `"unknown"`, `"true"`, `"false"`. |
| `show_whishlist` | string | Нет | Показать только товары из вишлиста. Значения: `"unknown"`, `"true"`, `"false"`. |
| `only_featured` | string | Нет | Показать только рекомендуемые товары. Значения: `"unknown"`, `"true"`, `"false"`. |
| `only_new` | string | Нет | Показать только новые товары. Значения: `"unknown"`, `"true"`, `"false"`. |
| `with_discount` | string | Нет | Показать только товары со скидкой. Значения: `"unknown"`, `"true"`, `"false"`. |
| `ordering` | string | Нет | Сортировка результатов (см. таблицу ниже). |

#### Значения ordering

| Значение | Описание |
|----------|----------|
| `popularity` | По популярности (по возрастанию) |
| `-popularity` | По популярности (по убыванию) |
| `avg_raiting` | По среднему рейтингу (по возрастанию) |
| `-avg_raiting` | По среднему рейтингу (по убыванию) |
| `real_price_usd` | По цене в USD (по возрастанию) |
| `-real_price_usd` | По цене в USD (по убыванию) |
| `flag_is_new` | По флагу новинки (по возрастанию) |
| `-flag_is_new` | По флагу новинки (по убыванию) |
| `flag_is_good_deal` | По флагу выгодной сделки (по возрастанию) |
| `-flag_is_good_deal` | По флагу выгодной сделки (по убыванию) |

#### Параметры paginate

| Поле | Тип | Описание |
|------|-----|----------|
| `page` | int | Номер страницы (начиная с 1). |
| `pp_items` | int | Количество товаров на странице. |

---

### Response (успешный, 200)

```json
{
  "form_errors": null,
  "success_message": "Success",
  "page_data": {
    "min_max": { ... },
    "variants": { ... },
    "selects": { ... },
    "products": {
      "data": [ ... ],
      "rpag": { ... }
    }
  },
  "spent": 1.18,
  "locale": "en",
  "url_name": "products_search"
}
```

#### Поля верхнего уровня

| Поле | Тип | Описание |
|------|-----|----------|
| `form_errors` | object \| null | Ошибки валидации формы. `null` при успехе. |
| `success_message` | string | Сообщение об успехе (`"Success"`). |
| `page_data` | object \| null | Данные страницы. `null` при ошибке. |
| `spent` | float | Время выполнения запроса в секундах. |
| `locale` | string | Текущая локаль ответа. |
| `url_name` | string | Имя маршрута (`"products_search"`). |

---

### page_data.products.data[] — Объект товара

```json
{
  "id": 171,
  "product_group_id": 171,
  "whishlist_id": null,
  "main_category": 3,
  "subscription_id": null,
  "is_digital": false,
  "locale": {
    "en": {},
    "ru": {
      "id": 171,
      "product_name": "Чокер из чёрной шпинели с жемчужиной",
      "product_title": "чокер из чёрной шпинели с жемчужиной",
      "product_slug": "choker-iz-chyornoj-shpineli-s-zhemchuzhinoj",
      "meta_description": "meta description ...",
      "meta_keywords": "product key1,product key2 ...",
      "product_description": "Описание товара в HTML формате"
    },
    "fr": {}
  },
  "discount": 1.0,
  "cart_counts": null,
  "base_price_dict": {
    "3": { "transform_value": 3657.0 },
    "2": { "transform_value": 103615.0 },
    "1": { "transform_value": 1219.0 }
  },
  "product_price_dict": {
    "3": { "transform_value": 3657.0 },
    "2": { "transform_value": 103615.0 },
    "1": { "transform_value": 1219.0 }
  },
  "images": {
    "small": [
      "https://helloworldbackey.storage.yandexcloud.net/ksushia_products/22274004/1.jpg"
    ],
    "full": []
  },
  "weight_dict": {
    "5": { "transform_value": 0.04 },
    "4": { "transform_value": 1.76 },
    "3": { "transform_value": 0.11 },
    "2": { "transform_value": 0.05 },
    "1": { "transform_value": 50.0 }
  },
  "length_dict": {
    "length": { "6": { "transform_value": 3.5 }, "4": { ... }, ... },
    "width":  { "6": { "transform_value": 2.5 }, ... },
    "height": { "6": { "transform_value": 3.5 }, ... }
  },
  "variants": {},
  "flags": {
    "flag_is_new": null,
    "flag_is_popular": null,
    "flag_is_good_deal": null,
    "flag_is_soon_be_out": true
  },
  "is_new_real": false,
  "seller": {
    "id": 7,
    "name": "seller 7",
    "raiting": 3.5
  },
  "status": {
    "status": 2,
    "status_display": "Published"
  },
  "c_real_left": 2,
  "promo": null,
  "feedback_stat": {
    "c_feedbacks": 0,
    "avg_raiting": 0.0
  }
}
```

#### Описание полей товара

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | int | Уникальный ID товара. |
| `product_group_id` | int | ID группы товаров (объединяет варианты). |
| `whishlist_id` | int \| null | ID записи вишлиста (если пользователь добавил). |
| `main_category` | int \| null | ID основной категории товара. |
| `subscription_id` | int \| null | ID подписки на товар. |
| `is_digital` | bool | Цифровой товар (не требует доставки). |
| `locale` | object | Локализованные данные (ключи: `"en"`, `"ru"`, `"fr"`). |
| `locale.{lang}.product_name` | string | Название товара. |
| `locale.{lang}.product_slug` | string | URL-slug товара. |
| `locale.{lang}.product_description` | string | Описание товара (может содержать HTML). |
| `discount` | float | Коэффициент скидки. `1.0` = без скидки. |
| `cart_counts` | int \| null | Количество этого товара в корзине. |
| `base_price_dict` | object | Базовая цена в различных валютах (ключ = ID валюты). |
| `product_price_dict` | object | Итоговая цена с учётом скидки. |
| `images` | object \| null | Изображения товара (`small` и `full` массивы URL). |
| `weight_dict` | object | Вес в различных единицах (ключ = ID ед. измерения). |
| `length_dict` | object | Габариты (`length`, `width`, `height`) в различных единицах. |
| `variants` | object | Варианты товара (цвет, размер и т.д.). |
| `flags` | object | Флаги: новинка, популярный, выгодная сделка, скоро закончится. |
| `is_new_real` | bool | Реальный признак новинки. |
| `seller` | object | Продавец: `id`, `name`, `raiting`. |
| `status` | object | Статус товара: `status` (код), `status_display` (текст). |
| `c_real_left` | int | Реальный остаток на складе. |
| `promo` | object \| null | Промо-акция (если есть). |
| `feedback_stat` | object | Статистика отзывов: `c_feedbacks`, `avg_raiting`. |

#### Варианты товара (variants)

Если у товара есть варианты (например, цвет), поле `variants` содержит:

```json
{
  "main_variant": {
    "id": 24,
    "value": [
      {
        "id": 31,
        "color": "#c81e1e",
        "locale": { "en": "", "fr": "", "ru": "test" },
        "c_published": 0,
        "reload_product": 356
      }
    ],
    "locale": { "en": "", "fr": "", "ru": "Общее свойство цвет" },
    "is_color": true,
    "second_exists": true
  }
}
```

| Поле | Тип | Описание |
|------|-----|----------|
| `main_variant.id` | int | ID типа варианта. |
| `main_variant.locale` | object | Название типа варианта на разных языках. |
| `main_variant.is_color` | bool | Является ли вариант цветовым. |
| `main_variant.second_exists` | bool | Есть ли вторичные варианты. |
| `main_variant.value[].id` | int | ID значения варианта. |
| `main_variant.value[].color` | string | HEX-код цвета (для цветовых вариантов). |
| `main_variant.value[].locale` | object | Название значения варианта. |
| `main_variant.value[].reload_product` | int | ID товара для загрузки при выборе этого варианта. |

---

### page_data.products.rpag — Пагинация

```json
{
  "has_next": true,
  "has_previous": false,
  "has_other_pages": true,
  "next_page_number": 2,
  "previous_page_number": null,
  "start_index": 1,
  "end_index": 2,
  "page": 1,
  "total_count": 293,
  "selected_count": 293,
  "pages": 147
}
```

| Поле | Тип | Описание |
|------|-----|----------|
| `has_next` | bool | Есть ли следующая страница. |
| `has_previous` | bool | Есть ли предыдущая страница. |
| `has_other_pages` | bool | Есть ли другие страницы. |
| `next_page_number` | int \| null | Номер следующей страницы. |
| `previous_page_number` | int \| null | Номер предыдущей страницы. |
| `start_index` | int | Индекс первого элемента на странице. |
| `end_index` | int | Индекс последнего элемента на странице. |
| `page` | int | Текущая страница. |
| `total_count` | int | Общее количество найденных товаров. |
| `selected_count` | int | Количество товаров после фильтрации. |
| `pages` | int | Общее количество страниц. |

---

### page_data.selects — Доступные фильтры

Содержит списки значений для дополнительных фильтров каталога.

| Ключ | Тип | Описание |
|------|-----|----------|
| `manufacture` | array | Список производителей (`id`, `name`, `image`). |
| `sellers` | array | Список продавцов (`id`, `seller_name`, `seller_raiting`, `seller_logo`). |
| `categories` | array | Список категорий с ID и локализованными именами. |
| `measures` | object | Минимальные и максимальные значения цен/весов/размеров. |
| `discounts` | object | Количество товаров со скидкой (`{"any": 15}`). |
| `raiting_above_45` | int | Количество товаров с рейтингом > 4.5. |

---

### page_data.variants — Типы вариантов

Словарь доступных типов вариантов для найденных товаров.

```json
{
  "variant_25": {
    "id": 25,
    "locale": {
      "en": {},
      "ru": { "variant_type_name": "Частное свойство" },
      "fr": {}
    },
    "options": [
      {
        "id": 33,
        "locale": { "en": "", "ru": "test2", "fr": "" },
        "color": "",
        "count": 1
      }
    ]
  }
}
```

---

### page_data.min_max — Диапазоны значений

Минимальные и максимальные значения цен, весов и размеров по всем найденным товарам. Ключи — ID валют/единиц измерения.

```json
{
  "max_price": { "1": { "transform_value": 26934.0, "real_value": 26934.0 } },
  "min_price": { "1": { "transform_value": 0.91, "real_value": 0.909 } },
  "max_weight": { ... },
  "min_weight": { ... },
  "max_length": { ... },
  "min_length": { ... },
  "max_height": { ... },
  "min_height": { ... },
  "max_width": { ... },
  "min_width": { ... }
}
```

#### ID валют

| ID | Код | Символ |
|----|-----|--------|
| 1 | USD | $ |
| 2 | RUB | ₽ |
| 3 | INV1 | # |

#### ID единиц веса

| ID | Единица |
|----|---------|
| 1 | г (граммы) |
| 2 | кг |
| 3 | lb |
| 4 | oz |
| 5 | вс (вымышленный) |

#### ID единиц длины

| ID | Единица |
|----|---------|
| 1 | см |
| 2 | мм |
| 3 | in |
| 4 | ft |
| 6 | (другие) |

---

## Примеры запросов

### 1. Базовый поиск

**Запрос:**

```bash
curl -X POST https://main.nointerest.ru/api/products/search \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "search_string": "брошь"
    },
    "paginate": {
      "page": 1,
      "pp_items": 15
    }
  }'
```

**Ответ (200):**

```json
{
  "form_errors": null,
  "success_message": "Success",
  "page_data": {
    "min_max": {
      "max_price": {
        "1": { "transform_value": 26934.0, "real_value": 26934.0 },
        "2": { "transform_value": 2289390.0, "real_value": 2289390.0 },
        "3": { "transform_value": 80802.0, "real_value": 80802.0 }
      },
      "min_price": {
        "1": { "transform_value": 0.91, "real_value": 0.909 },
        "2": { "transform_value": 77.27, "real_value": 77.265 },
        "3": { "transform_value": 2.73, "real_value": 2.727 }
      }
    },
    "variants": {
      "variant_25": {
        "id": 25,
        "locale": { "ru": { "variant_type_name": "Частное свойство" } },
        "options": [
          { "id": 33, "locale": { "ru": "test2" }, "color": "", "count": 1 }
        ]
      }
    },
    "selects": {
      "manufacture": [
        { "id": 1, "name": "Ksushia", "image": "https://..." }
      ],
      "sellers": [
        { "id": 101, "seller_name": "seller name1x", "seller_raiting": 0.0 }
      ],
      "categories": [
        { "id": 1, "value": 1, "locale": { "ru": { "cg_name": "Броши" } } }
      ],
      "discounts": { "any": 15 },
      "raiting_above_45": 5
    },
    "products": {
      "data": [
        {
          "id": 171,
          "product_group_id": 171,
          "is_digital": false,
          "locale": {
            "ru": {
              "product_name": "Чокер из чёрной шпинели с жемчужиной",
              "product_slug": "choker-iz-chyornoj-shpineli-s-zhemchuzhinoj",
              "product_description": "Описание товара..."
            }
          },
          "discount": 1.0,
          "base_price_dict": {
            "1": { "transform_value": 1219.0 },
            "2": { "transform_value": 103615.0 }
          },
          "product_price_dict": {
            "1": { "transform_value": 1219.0 },
            "2": { "transform_value": 103615.0 }
          },
          "images": {
            "small": ["https://helloworldbackey.storage.yandexcloud.net/.../1.jpg"],
            "full": []
          },
          "variants": {},
          "flags": {
            "flag_is_new": null,
            "flag_is_popular": null,
            "flag_is_good_deal": null,
            "flag_is_soon_be_out": true
          },
          "seller": { "id": 7, "name": "seller 7", "raiting": 3.5 },
          "status": { "status": 2, "status_display": "Published" },
          "c_real_left": 2,
          "feedback_stat": { "c_feedbacks": 0, "avg_raiting": 0.0 }
        }
      ],
      "rpag": {
        "has_next": true,
        "has_previous": false,
        "page": 1,
        "total_count": 293,
        "selected_count": 293,
        "pages": 147
      }
    }
  },
  "spent": 1.18,
  "locale": "en",
  "url_name": "products_search"
}
```

### 2. Поиск с сортировкой по цене (убывание)

**Запрос:**

```bash
curl -X POST https://main.nointerest.ru/api/products/search \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "search_string": "серьги",
      "ordering": "-real_price_usd"
    },
    "paginate": {
      "page": 1,
      "pp_items": 10
    }
  }'
```

### 3. Поиск только новых товаров со скидкой

**Запрос:**

```bash
curl -X POST https://main.nointerest.ru/api/products/search \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "search_string": "чокер",
      "only_new": "true",
      "with_discount": "true"
    },
    "paginate": {
      "page": 1,
      "pp_items": 20
    }
  }'
```

---

## Ошибки

### Слишком короткий поисковый запрос

Если `search_string` содержит менее 2 символов или отсутствует:

```json
{
  "form_errors": {
    "__all__": [
      {
        "message": "Please type at least 2 symbsols to search a product.",
        "code": ""
      }
    ]
  },
  "success_message": "Success",
  "page_data": null,
  "spent": 1.05,
  "locale": "en",
  "url_name": "products_search"
}
```

### Некорректный формат тела запроса

Если тело запроса не является валидным JSON:

```json
{
  "form_errors": {
    "__all__": [
      {
        "message": "Body Request Error",
        "code": ""
      }
    ]
  },
  "success_message": null,
  "page_data": null
}
```

### Неверный HTTP-метод

При использовании GET вместо POST:

```
HTTP/1.1 405 Method Not Allowed
Allow: POST
```

---

## Статусы товаров

| Код | Описание |
|-----|----------|
| 2 | Published (опубликован) |
| -3 | Low stock (мало на складе) |

---

## Заметки

- Все цены представлены в `transform_value` — значении, пересчитанном в соответствующую валюту.
- Ключи в `base_price_dict` и `product_price_dict` соответствуют ID валют (1=USD, 2=RUB, 3=INV1).
- Поле `locale` во всех объектах содержит локализованные данные. Доступные локали: `en`, `ru`, `fr`.
- Пустой объект в `locale` (например, `"en": {}`) означает, что перевод для данной локали не задан.
- Аутентификация не требуется для этого эндпоинта.
