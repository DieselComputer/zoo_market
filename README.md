# Проект

Зоология - интернет-магазин зоотоваров, маркетплейс.
Бюджет: 15 000 000 - 20 000 000 р.

| Срок | Функции |
|------|-----------|
| 0–3 месяца | Продажа еды для животных и прочих товаров |
| 3–6 месяцев | Донаты в приюты, продажа породистых щенков и котят (объявления) |
| ~1 год | Запись в ветеринарные клиники |
| ~1,5 года | Услуги для животных (груминг, выгул) |
| 2 года | Полный функционал; выход на Центральную Россию |

# Технические требования

**Платформа:** веб-сайт

**Инфраструктура:** в облаке

**Оплата:** онлайн

**Доставка:** интеграция с курьерской службой (2гис, яндекс); самовывоз из магазина

**Интеграция с 1С:** синхронизация каталога товаров с 1С

**Уведомления:** email, push и SMS рассылки

**Поисковая система:** по ключевым словам

**Система лояльности:** накопительные скидки и другие механики

**Идентификация клиента:** по номеру телефона

**Рекомендательная система:** фиксируются действия покупателя (покупки, лайки) и на их основе формируются рекомендации

# User Story

| Я как... | хочу... | чтобы... | Решение в проекте |
|------|------|-----------|-----------|
| Новый покупатель с попугаем | Сразу просмотреть товары, которые подходят моему питомцу | Не тратить время на поиск среди кучи товаров для кошек и собак | Отдельные вкладки каталога (для кошек / для собак / для птиц и т.д.); Фильтры или подкаталоги для пород/видов животных (для крупных попугаев / для мелких попугаев / для канареек и т.д.) |
| Занятой владелец кошки | Повторить заказ в два клика | Не тратить время на повторный поиск корма и наполнителя каждый месяц | В разделе «Мои заказы» напротив завершенных покупок кнопка «Повторить заказ» |
| Владелец собаки с аллергией | Отфильтровать корма и лакомства по составу | Выбрать подходящий товар для питомца без необходимости читать состав каждого корма | В каталоге кормов блок фильтров по составу; Небольшой блок фильтров с исключением компонентов, наиболее часто вызывающих проблемы |
| Пара со сто одним щенком далматинца, у которой внезапно закончился корм вечером | Отсортировать товары по наличию в ближайшем магазине для самовывоза сегодня | Не оставлять питомцев голодными до утра следующего дня | В каталоге возможность выбрать наличие товаров по конкретным магазинам; Дополнительная услуга доставки товаров со склада 24/7 |
| Одинокая владелица пяти кошек и котов разных пород и возрастов | Видеть стоимость одного грамма корма и ориентировочный расход в день при вводе веса кота | Понимать, на сколько дней хватит мешка и сориентироваться по количеству и цене | Мини-калькулятор в карточке корма с полем ввода веса и возраста питомца; Выводится рекомендуемая суточная норма и количество дней, на которое хватит выбранного корма |


# UML

<img width="1179" height="858" alt="TLJRRjD047tVhrZrFQYv9n92bVW6Fi2uJXernCXnU46Lt8JBGo8g458b7e323wIcQKmIDxym-qUS7UtYDIsosZsZEMSkCviz6iTU54zU38KO1hrOng6C1lsJM1uFei2F1-582C-FmqWUq3UweusQqPwMQaehsgh5WVJ6ikSBpVL6_M4W3_2z5XA1-a5y4aHis0YVQ0NbXhQKKKuPKCOHN" src="https://github.com/user-attachments/assets/3024d02b-27dc-4e38-ab83-d18709c4af32" />

```UML
@startuml

left to right direction

actor "Покупатель" as fc
rectangle " " {
  together {
  actor "Ветклиники" as vet
  actor "Курьерские службы" as courier
  actor "1С" as oc
  actor "Банк" as bank
  }
}

rectangle "Зоология" {

  package "Товары" {
  usecase "Поиск товаров" as UC0
  usecase "Просмотр каталога товаров" as UC1
  usecase "Добавление в избранное" as UC4
  usecase "Рекомендации товаров" as UC9
  usecase "Оформление заказа" as UC10
  usecase "Получение товара" as UC5
  usecase "Самовывоз" as UC5.1
  usecase "Доставка" as UC5.2

  }
  package "Услуги" {
  usecase "Донат в приюты" as UC2
  usecase "Запись в ветклинику" as UC6
  usecase "Услуги для животных" as UC7
  usecase "Покупка животных" as UC8
}
  
  usecase "Оплата онлайн" as UC3
  
}

fc --> UC0
fc --> UC1
fc --> UC2
fc --> UC4
fc --> UC5
fc --> UC6
fc --> UC7
fc --> UC8
fc --> UC10

UC0 --> UC1 
UC10 --> UC9
UC5 --> UC5.1
UC5 --> UC5.2
UC10 --> UC3
UC6 --> UC3
UC7 --> UC3
UC8 --> UC3
UC0 --> UC9
UC4 --> UC9
UC9 --> UC1
UC5 <- UC10

UC6 --> vet
UC1 --> oc
UC3 --> bank
UC5.2 --> courier

@enduml 
```
## Создание заказа

<img width="1105" height="720" alt="fLJBRjD05DtFLrnbJHRTHWXLoWU0n1SCZHUHGgXYi-YkYGj52XAYGe8D3OKVSACESHyP_yAzVyIPcHW_v4P2B2p5u_CuvruxXt6YPydRrnEbZv8tC-8LMxwJb0lEPC66x-MZEWPaV3G-rjE4Udo1qskPSyQtikYHZcau6KVJf0MxOYEdlEPSviGReEzmRQ2-zfpdir4qsqS" src="https://github.com/user-attachments/assets/11910d42-8691-4465-b005-44a5a6c7cbcd" />


```UML
@startuml
actor Покупатель
participant "Вебсайт" as Client
participant "Сервис заказов" as Order
participant "Сервис платежей" as Pay
database "1C" as 1C
participant "Платёжная система" as Sys

Покупатель -> Client: Оформление заказа
Client -> Order: Создание заказа
Order -> 1C: Резерв товара
Client <-- Order: Заказ создан

Client -> Pay: Инициализация платежа
Pay -> Sys: Транзакция
Pay <-- Sys: Данные транзакции
Client <-- Pay : Направление на оплату

Покупатель -> Sys: Ввод карты, оплата
alt Оплата прошла
 Pay <- Sys: Транзакция: успех
 Order <- Pay : Передача статуса оплаты: оплачен
 Order -> 1C: Запись факта оплаты
else Оплата не прошла
 Pay <- Sys: Транзакция: неудача
Order <- Pay : Передача статуса оплаты: не оплачен

end
Client <-- Order: Обновление статуса оплаты
Покупатель <-- Client: Уведомление о статусе оплаты
@enduml
```

# ERD

<img width="1005" height="695" alt="image" src="https://github.com/user-attachments/assets/e08996b1-3c14-403d-adec-551bf0f3a818" />


# BPMN

<img width="1455" height="849" alt="bpmn" src="https://github.com/user-attachments/assets/e81a74b7-2e99-4dcd-a8c3-afd5fb5c258f" />

```DBML
Table favs {
  user_id integer [not null]
  product_id integer [not null]
}

Table users {
  id integer [primary key]
  username varchar [not null]
  phone varchar [not null]
  date_of_birth date [not null]
  email varchar
  created_at timestamp
}

Table orders {
  id integer [primary key]
  user_id integer [not null]
  status varchar
  created_at timestamp
}
Table products {
  id integer [primary key]
  title varchar
  cost integer
  discount integer

}
Table products_list {
  id integer [primary key]
  order_id integer [not null]
  product_id integer [not null]
  quantity integer [not null]
}


Ref user_posts: orders.user_id ?> users.id // many-to-one

Ref: users.id <? favs.user_id

Ref: products.id <? favs.product_id

Ref: products_list.product_id ?> products.id
Ref: products_list.order_id ?> orders.id

```

# C4

<img width="1417" height="587" alt="c4" src="https://github.com/user-attachments/assets/5c12f538-4ed7-4a3d-9284-8ed3d3e123a6" />

```C4
specification {
  element actor {
    style {
      shape person
      color secondary
    }
  }
  element externalSystem {
    style {
      color muted
    }
  }
  element system
  element container
  element component
}

model {
  user = actor 'Пользователь' {
    description 'Ищет товары, покупает, донатит, записывает питомца к ветеринару'
  }
  breeder = actor 'Заводчик' {
    description 'Размещает кошек и собак на продажу'
  }
  staff = actor 'Сотрудник' {
    description 'Оформляет, выдаёт заказы'
  }
  admin = actor 'Администратор' {
    description 'Управляет каталогом, заказами, услугами и пользователями'
  }

  softwareSystem = system 'Вебсайт Зоологии' {
    description 'Интернет-магазин. Каталог, запись к ветеринарам, связь с заводчиками'
  }
  bank = externalSystem 'Банк' {
    description 'Онлайн оплата'
  }

  courier = externalSystem 'Курьерская служба' {
    description 'Доставка заказов'
  }

  fund = externalSystem 'Фонд' {
    description 'Пожертвования'
  }

  vet = externalSystem 'Ветклиники' {
    description 'Запись на приём в ветклиники'
  }

  oc = externalSystem '1С' {
    description 'Учёт'
  }

  user -> softwareSystem 'Использует'
  breeder -> softwareSystem 'Размещает объявления'
  staff -> softwareSystem 'Обрабатывает'
  admin -> softwareSystem 'Управляет'
  softwareSystem -> bank 'Выполняет транзакции'
  softwareSystem -> oc 'Сохраняет данные'
  softwareSystem -> vet 'Обрабатывает записи в клиники'
  softwareSystem -> courier 'Передаёт заказы для доставки'
  softwareSystem -> fund 'Передаёт пожертвования'
}

views {
  view index {
    title 'Зоология'
    include *
  }
}
```

# OpenApi
```YAML
{
  "openapi": "3.0.0",
  "info": {
    "version": "1.0.0",
    "title": "Petstore",
    "description": "A totally not rewritten API",
    "license": {
      "name": "Apache 2.0",
      "url": "https://www.apache.org/licenses/LICENSE-2.0.html"
    }
  },
  "servers": [
    {
      "url": "https://petstore.swagger.io/v2"
    }
  ],
    "paths": {
    "/pets": {
      "get": {
        "description": "Returns all pets from the system that the user has access to\nNam sed condimentum est. Maecenas tempor sagittis sapien, nec rhoncus sem sagittis sit amet. Aenean at gravida augue, ac iaculis sem. Curabitur odio lorem, ornare eget elementum nec, cursus id lectus. Duis mi turpis, pulvinar ac eros ac, tincidunt varius justo. In hac habitasse platea dictumst. Integer at adipiscing ante, a sagittis ligula. Aenean pharetra tempor ante molestie imperdiet. Vivamus id aliquam diam. Cras quis velit non tortor eleifend sagittis. Praesent at enim pharetra urna volutpat venenatis eget eget mauris. In eleifend fermentum facilisis. Praesent enim enim, gravida ac sodales sed, placerat id erat. Suspendisse lacus dolor, consectetur non augue vel, vehicula interdum libero. Morbi euismod sagittis libero sed lacinia.\n\nSed tempus felis lobortis leo pulvinar rutrum. Nam mattis velit nisl, eu condimentum ligula luctus nec. Phasellus semper velit eget aliquet faucibus. In a mattis elit. Phasellus vel urna viverra, condimentum lorem id, rhoncus nibh. Ut pellentesque posuere elementum. Sed a varius odio. Morbi rhoncus ligula libero, vel eleifend nunc tristique vitae. Fusce et sem dui. Aenean nec scelerisque tortor. Fusce malesuada accumsan magna vel tempus. Quisque mollis felis eu dolor tristique, sit amet auctor felis gravida. Sed libero lorem, molestie sed nisl in, accumsan tempor nisi. Fusce sollicitudin massa ut lacinia mattis. Sed vel eleifend lorem. Pellentesque vitae felis pretium, pulvinar elit eu, euismod sapien.\n",
        "operationId": "findPets",
        "parameters": [
          {
            "name": "tags",
            "in": "query",
            "description": "tags to filter by",
            "required": false,
            "style": "form",
            "schema": {
              "type": "array",
              "items": {
                "type": "string"
              }
            }
          },
          {
            "name": "limit",
            "in": "query",
            "description": "maximum number of results to return",
            "required": false,
            "schema": {
              "type": "integer",
              "format": "int32"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "pet response",
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Pet"
                  }
                }
              }
            }
          },
          "default": {
            "description": "unexpected error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Error"
                }
              }
            }
          }
        }
      },
      "post": {
        "description": "Creates a new pet in the store. Duplicates are allowed",
        "operationId": "addPet",
        "requestBody": {
          "description": "Pet to add to the store",
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/NewPet"
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "pet response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Pet"
                }
              }
            }
          },
          "default": {
            "description": "unexpected error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Error"
                }
              }
            }
          }
        }
      }
    },
    "/pets/{id}": {
      "get": {
        "description": "Returns a user based on a single ID, if the user does not have access to the pet",
        "operationId": "find pet by id",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "ID of pet to fetch",
            "required": true,
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "pet response",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Pet"
                }
              }
            }
          },
          "default": {
            "description": "unexpected error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Error"
                }
              }
            }
          }
        }
      },
      "delete": {
        "description": "deletes a single pet based on the ID supplied",
        "operationId": "deletePet",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "ID of pet to delete",
            "required": true,
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        ],
        "responses": {
          "204": {
            "description": "pet deleted"
          },
          "default": {
            "description": "unexpected error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Error"
                }
              }
            }
          }
        }
      }
    }
  },
    "components": {
    "schemas": {
      "Pet": {
        "allOf": [
          {
            "$ref": "#/components/schemas/NewPet"
          },
          {
            "type": "object",
            "required": ["id"],
            "properties": {
              "id": {
                "type": "integer",
                "format": "int64"
              }
            }
          }
        ]
      },
      "NewPet": {
        "type": "object",
        "required": ["name"],
        "properties": {
          "name": {
            "type": "string"
          },
          "tag": {
            "type": "string"
          }
        }
      },
      "Error": {
        "type": "object",
        "required": ["code", "message"],
        "properties": {
          "code": {
            "type": "integer",
            "format": "int32"
          },
          "message": {
            "type": "string"
          }
        }
      }
    }
  }
}
```
