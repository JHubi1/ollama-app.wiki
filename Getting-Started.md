This page will guide you through initial setup for Ollama App. Following these steps is highly recommended. You haven't installed Ollama App yet? [Follow there steps](https://github.com/JHubi1/ollama-app#installation).

## Initial Setup

After installing the app and opening it for the first time, you'll encounter this popup:

| <img src="https://github.com/JHubi1/ollama-app/raw/main/assets/screenshots/flutter_01.png" alt="welcome instructions" height="720" /> |
|-|

Go through the welcome dialog one by one, you should read the page's content, but you don't have to.

### Setting up the host

> [!WARNING]
> Before continuing to the next steps, you may have to follow a few extra steps to make your Ollama instance accessible from outside of your local device. Visit [issue #5](https://github.com/JHubi1/ollama-app/issues/5) to learn more.

| ![initial notification](https://github.com/JHubi1/ollama-app/raw/main/assets/screenshots/flutter_02.png) | ![open sidebar](https://github.com/JHubi1/ollama-app/raw/main/assets/screenshots/flutter_26.png) | ![set host input](https://github.com/JHubi1/ollama-app/raw/main/assets/screenshots/flutter_03.png) |
|-|-|-|

After going through that, you'll get a small snack bar notifying you that you have to set the host. For that, open the sidebar (swipe from the left to right or click the icon in the top left corner) and click on settings. There you'll find all app-related settings, you should go through them, but for the initial setup, only the first one is important.

In the big host text field, you have to enter the base URL of your instance. The port is required unless the port number matches the protocol (443 for HTTPS or 80 for HTTP). After that, click the save icon right next to the text field.

To learn more about the host setting, visit [Settings](https://github.com/JHubi1/ollama-app/wiki/Components#host). You encountered any difficulties? [Open a new issue](https://github.com/JHubi1/ollama-app/issues/new)

## Next Steps

You have successfully set up Ollama App. Now you can just chat. You can enter a message and press the send icon that appears. If you still want to learn more, you could visit the [Component Documentation](https://github.com/JHubi1/ollama-app/wiki/Components) and get to know with every component in detail.