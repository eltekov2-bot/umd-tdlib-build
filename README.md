# TDLib 1.8.71 для Windows x64

Рецепт сборки JSON-интерфейса официальной TDLib в GitHub Actions. В репозитории хранятся только сценарий сборки и закреплённые версии. На облачную машину передаются общедоступные исходники TDLib и vcpkg. Для сборки и проверки не требуется вход в Telegram.

## Запуск

В публичном репозитории `umd-tdlib-build` откройте **Actions → Build TDLib Windows x64 → Run workflow** и выберите ветку `main`. Используются стандартные облачные машины `windows-2022` и `ubuntu-24.04`. У сборки предел в 90 минут. Артефакты хранятся семь дней. [Тарификация GitHub Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions)

Сценарий получает официальный коммит TDLib, собирает цель `tdjson` в режиме Release и упаковывает четыре DLL, лицензии, список зависимостей и контрольные суммы. Криптографическая библиотека и zlib берутся из закреплённого реестра vcpkg. Windows C++ Runtime предоставляет система, на которой будет использоваться DLL.

## Проверка результата

1. Дождитесь успешного завершения заданий **Build and attest** и **Verify attestation**.
2. Скачайте артефакт **tdlib-windows-x64**. После распаковки архива GitHub сохраните вложенный `tdlib-1.8.71-windows-x64.zip` в исходном виде. Аттестация относится к этому ZIP.
3. Сверьте SHA‑256 вложенного ZIP со значением в итогах задания **Verify attestation**. Там же зафиксирован идентификатор коммита с рецептом сборки. Артефакт **tdlib-verification** содержит вывод проверки в JSON и контрольную сумму ZIP.
4. Перед загрузкой DLL проверьте содержимое ZIP и SHA‑256 файлов по `SHA256SUMS.txt`. Файл `build-record.json` содержит версии и коммиты сборки.

Для независимой сверки можно использовать GitHub CLI. Подставьте имя владельца и полный коммит рецепта из проверенного запуска.

```powershell
gh attestation verify .\tdlib-1.8.71-windows-x64.zip `
  --repo OWNER/umd-tdlib-build `
  --signer-workflow OWNER/umd-tdlib-build/.github/workflows/build-tdlib.yml `
  --source-ref refs/heads/main `
  --source-digest RECIPE_COMMIT `
  --deny-self-hosted-runners
```

Аттестация связывает SHA‑256 архива с репозиторием, сценарием и запуском GitHub Actions. Закреплённые параметры и версии среды позволяют проверить процесс сборки. [Проверка аттестаций через GitHub CLI](https://cli.github.com/manual/gh_attestation_verify)
