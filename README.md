# Домашнее задание к занятию "`Вычислительные мощности. Балансировщики нагрузки`" - `Демин Герман`

### Задание 1

`nano providers.tf`

[providers.tf](providers.tf)

`nano variables.tf`

[variables.tf](variables.tf)

`yc iam create-token`

`nano terraform.tfvars`

Сюда по аналогии с .env с прошлого занятия записываю token, cloud_id и folder_id

`nano main.tf`

[main.tf](main.tf)

`nano outputs.tf`

[outputs.tf](outputs.tf)

`terraform init`

`terraform plan`

`terraform apply`

![tf](/img/tf.jpg)

Проверяем картинку

![kat](/img/kat.jpg)

Проверка балансировщика

![balance](/img/balance.jpg)
