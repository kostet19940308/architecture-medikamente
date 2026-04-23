# Задание 3
## Таблица классификации данных и инструменты защиты
| Данные | В чем необходимость защиты | Инструменты защиты |
|-|-|-|
| Персональные данные(PII)|  - Соотвествие требованиям  ФЗ-152 <br> - Репутационные риски |**At Rest:** AES-256, File Anonymization Service, column-level encryption<br>**In Transit:** HTTPS, TLS 1.3, JWT токены<br>**In Use:** RBAC - Keylock |
| Медицинские данные(MED)|  - Репутационные риски <br> - Врачебная тайна |**At Rest:** AES-256-GCM (Vault), PostgreSQL TDE, Encrypted backups<br>**In Transit:** TLS 1.3, токенизация ФИО<br>**In Use:** RBAC - keylock, RLS в БД, маскирование в UI |
| Финансовые данные(FIN)|  - Коммерческая тайна <br> - Врачебная тайна |**At Rest:** PostgreSQL TDE, миграция Excel → БД<br>**In Transit:** TLS 1.3<br>**In Use:** PAN Masking (последние 4 цифры), Role separation, Transaction Logging |
| Внутренние данные (INT)|  - Коммерческая тайна <br> - Возможности для взлома |**At Rest:** Vault, Secret Rotation<br>**In Transit:** TLS 1.3<br>**In Use:**  Least Privilege, IP Whitelisting |
| Логи (LOG)|  - Могут содержать чувствительные данные |**At Rest:** Log Encryption, Log Retention (6 мес)<br>**In Transit:** TLS 1.3<br>**In Use:**  PII Obfuscation в логах, RBAC (только аудиторы), Read-Only Access |