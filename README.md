# Замена мебели в интерьере через ComfyUI

Workflow меняет диван на исходном изображении комнаты. Модель генерирует участок внутри маски, после чего ComfyUI накладывает его на исходный кадр.

![Серая и зелёная версии дивана на одном кадре](samples/before-after.jpg)

## Как запустить

1. Установите [ComfyUI](https://docs.comfy.org/installation/manual_install).
2. Скачайте [v1-5-pruned-emaonly.safetensors](https://huggingface.co/sd-research/stable-diffusion-v1-5/blob/main/v1-5-pruned-emaonly.safetensors) в папку `ComfyUI/models/checkpoints/`.
3. Скопируйте `samples/interior-before.png` и `samples/interior-mask.png` в папку `ComfyUI/input/`.
4. Откройте `workflow.json` в ComfyUI и запустите граф. Готовый PNG появится в папке `ComfyUI/output/` с префиксом `interior-after`. Все узлы встроенные.

Белая область маски задаёт зону редактирования, чёрная сохраняет исходник, серая сглаживает границу. Размеры маски и фото должны совпадать. Чтобы заменить другой предмет, подготовьте маску и измените описание в узле **Replacement furniture**. Для получения вариантов меняйте seed.

`workflow-api.json` содержит тот же граф для локального API. Передайте его как значение поля `prompt` в теле запроса `POST /prompt`.

## Результат проверки

Прогон через локальный API ComfyUI на GeForce RTX 3060 Laptop GPU с 6 ГБ VRAM. Размер кадра 768 × 512. ComfyUI обработал запрос за **9,04 секунды** на уже запущенном сервере, пик видеопамяти по `nvidia-smi` составил **2720 МиБ**. Сравнение двух PNG показало **0 изменённых пикселей вне маски**.

Версия ComfyUI для прогона — [`9e7bef5`](https://github.com/Comfy-Org/ComfyUI/commit/9e7bef501473f86a55fa6a2a6b8eb651e0f1ceac), PyTorch 2.11.0+cu128. Исходный кадр с серым диваном, растением и окном создан в ImageGen. Правка выполнена через опубликованный граф ComfyUI. Пример показывает локальную замену одного предмета.
