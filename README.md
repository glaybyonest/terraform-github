# terraform-github

Учебный проект Terraform для управления ресурсами GitHub (практическая работа № 13).
Провайдер `integrations/github` создаёт репозиторий `devops-terraform-lab`, правило защиты
ветки `main`, приглашение коллаборатора и webhook на события репозитория.

## Состав

| Файл | Назначение |
|---|---|
| `providers.tf` | версия Terraform и провайдера, настройка провайдера |
| `variables.tf` | входные переменные |
| `main.tf` | ресурсы и output |
| `terraform.tfvars` | значения переменных (не хранится в Git) |
| `terraform.tfvars.example` | заглушки для воспроизведения |

## Порядок запуска

```bash
cp terraform.tfvars.example terraform.tfvars   # заменить заглушки
export GITHUB_TOKEN=...                        # токен classic с областью public_repo
terraform init
terraform plan -out=lab.tfplan
terraform show lab.tfplan                      # проверить состав изменений
terraform apply lab.tfplan
```

Файлы состояния `terraform.tfstate`, планы `*.tfplan` и `terraform.tfvars` в Git не
хранятся (см. `.gitignore`). Для существующей инфраструктуры нужен исходный state либо
импорт объектов: клонирование репозитория состояние Terraform не восстанавливает.

Защита ветки реализована правилом репозитория (ruleset): требуется одно одобрение PR и
сброс устаревших одобрений при новом коммите.
