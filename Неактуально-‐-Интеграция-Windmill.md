# **НЕАКТУАЛЬНО.** Интеграция Nextcloud Forms -> Windmill

> ⚠️Windmill убран из стека. Связка форм с таблицами теперь
> работает через сервис `cron-worker` (см. `deploy/cron-worker.sh` и
> `deploy/docker-compose.yml` -> service `cron-worker`), который изнутри
> compose-сети периодически вызывает `occ background-job:execute` для джобы
> `OCA\Forms\BackgroundJob\SyncSubmissionsWithLinkedFileJob`. Никакой
> отдельной OAuth-связки с внешним workflow-движком больше не нужно -
> в формах достаточно нажать «Создать электронную таблицу» во вкладке
> «Результаты», и связь будет жить внутри Nextcloud.
>
---

После запуска стека в `deploy/docker-compose.yml` автоматически поднимаются сервисы:
- `windmill-db` — PostgreSQL для Windmill
- `windmill` — Windmill server
- `windmill-worker` — исполнитель workflow

---

## Настройка OAuth-подключения

1. Откройте Windmill по адресу http://windmill.local:8000

2. Войдите в workspace admin.

   ![Вход в Windmill](images/image1.png)

3. Перейдите в `Settings -> Workspace -> Native Triggers`.

   ![Настройки 1](images/image2.png)
   ![Настройки 2](images/image3.png)

4. Укажите `Nextcloud base URL`: `http://nextcloud.local:8080`

5. Получите `Client ID` и `Client Secret`, выполнив скрипт из папки `deploy/`:
```bash
   ./create_windmill_oauth.sh
```

6. Нажмите `Connect`.

7. Подтвердите доступ учётной записью Nextcloud и дождитесь возврата в Windmill.

8. Во всплывающем окне `Configure your instance settings to get started` нажмите `Skip`.

9. В окне `Save Nextcloud credentials as resource` нажмите `Save`.

   ![Настройки 3](images/image4.png)

10. Убедитесь, что статус подключения стал `Connected`.

    ![Проверка connection](images/image5.png)

---

## Создание Windmill workflow

1. На главной странице рядом с кнопкой `+flow` выберите `Import from YAML`.
2. Вставьте содержимое файла `windmill_workflow.yaml`.
3. В блоке `Triggers` добавьте Nextcloud.
4. Нажмите `Deploy`.
5. Убедитесь, что в `Triggers` отображается Nextcloud.

После этого в панели `Runs` будут отображаться запросы при отправке формы в Nextcloud.

---

## Проверка интеграции

1. Откройте `Settings -> Workspace -> Native Triggers -> Nextcloud` — статус должен быть `Connected`.

2. Создайте тестовый flow: `New Flow -> Triggers -> + -> Nextcloud`. В списке событий не должно быть ошибки `No events available`.

3. Отправьте тестовый ответ в Nextcloud Forms и убедитесь, что у flow появился новый `Run`.

4. Если запусков нет — проверьте логи:
```bash
   docker logs --tail 200 windmill-server
```

   Ищите ошибки вида `Failed to exchange code for token`.

### Создание и отправка формы
Настройку и заполнение формы можно посмотреть в [демо ролике](https://github.com/moevm/mse1h2026-table/blob/reports/docs/forms-prototype.mp4) 

После настройки Windmill, данные из формы попадают в систему следующим образом:
1. В разделе "Формы" Nextcloud создайте новую или выберите существующую форму и добавьте в нее необходимые вопросы.
2. Во вкладке `Поделиться` можно настроить саму форму, а также сгенерировать ссылку для общего доступа.
![Проверка настройки](images/image6.png)
3. Во вкладке `Результаты` формы нажмите `Создать электронную таблицу`, чтобы связать форму с хранилищем данных.
4. При отправке ответа в Nextcloud Forms генерируется событие, которое перехватывается Windmill через триггер, настроенный в пункте `Создание Windmill workflow`.
