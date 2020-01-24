Welcome to the CANable_USB_CAN wiki!

Here is a project for the [CANable interface](https://canable.io/) from protofusion.org. is a small low-cost open source USB to CAN adapter.

The source is based off my original project [USB to CAN](https://github.com/karlyamashita/USB_to_CAN) for the STM32F4-Discovery kit. The only difference is that this project doesn't use the FreeRTOS and the CAN baud rate is calculated off 48 mHz instead of 42 mHz. It uses the same libraries in my [CommonLibraries](https://github.com/karlyamashita/common_libraries) that i use for my past projects.

Here is a YouTube video of compiling the project in STM32CubeIDE https://www.youtube.com/watch?v=oe5JmYYAZy0
