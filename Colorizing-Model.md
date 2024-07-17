### Overview

The `imaged::SDK` provides a powerful tool for colorizing black-and-white images. This guide explains how to configure and use the Colorizer model within the SDK, as well as how to set up and run unit tests to verify its functionality.

### Configuration Options

The `ConfigurationOptions` class manages the settings required by the SDK, including the path to the Colorizer model. These settings can be loaded from JSON files and modified dynamically at runtime.

#### Setting Configuration Options

To use the Colorizer model, you need to specify the path to the model file in the configuration options. This can be done using the `set` method:

```cpp
imaged::SDK::AI ai;
auto &config = ai.getOptions();
config.loadOptions();

config.set("colorizer.model", "../assets/unit_tests/models/colorizer.onnx");
```

Here, `colorizer.model` is the key representing the path to the Colorizer model file. Ensure that the path you provide points to the correct location of the model file on your system.

### Colorizer Model

The Colorizer model is used to add color to black-and-white images. Follow these steps to configure, load, and use the Colorizer model.

#### Setting the Colorizer Model Path

```cpp
config.set("colorizer.model", "../assets/unit_tests/models/colorizer.onnx");
```

#### Loading the Colorizer Model

```cpp
ai.loadModel(imaged::SDK::ModelType::colorizer);
```

#### Running Colorizer Inference

With the Colorizer model loaded, you can now run inference to colorize black-and-white images. The `colorize` method is used for this purpose:

```cpp
imaged::SDK::Image image;
bool success = image.load("../assets/unit_tests/images/colorize.jpg");
if (success) {
    auto response = ai.colorize(image);
    if (response.error) {
        printf("failed to colorize image %s\n", response.message.c_str());
    } else {
        image.save("../assets/unit_tests/images/outputs/colorize.jpg");
    }
}
```

In this example, an image is loaded and passed to the `colorize` method. The method returns a `Response` object containing an error code and a message. If the colorization is successful, the colorized image is saved to the specified path.

#### Unloading the Colorizer Model

```cpp
ai.unloadModel(imaged::SDK::ModelType::colorizer);
```

### Example Usage

Here’s a complete example demonstrating the setup, loading, and inference process for the Colorizer model:

```cpp
int main(int argc, char **argv) {
    imaged::SDK::AI ai;
    auto &config = ai.getOptions();
    config.loadOptions();

    config.set("colorizer.model", "../assets/unit_tests/models/colorizer.onnx");

    ai.loadModel(imaged::SDK::ModelType::colorizer);

    imaged::SDK::Image image;
    bool success = image.load("../assets/unit_tests/images/colorize.jpg");
    if (!success) {
        printf("failed to load ../assets/unit_tests/images/colorize.jpg\n");
    } else {
        auto response = ai.colorize(image);
        if (response.error) {
            printf("failed to colorize image %s\n", response.message.c_str());
        } else {
            image.save("../assets/unit_tests/images/outputs/colorize.jpg");
        }
    }

    ai.unloadModel(imaged::SDK::ModelType::colorizer);

    return 0;
}
```

### Conclusion

The `imaged::SDK` provides comprehensive tools for colorizing black-and-white images. By setting the appropriate configuration options, loading the model, and running inference, you can leverage these powerful features in your applications. The unit tests ensure that these functionalities work as expected, providing confidence in the reliability of the SDK. Any files saved in the `outputs` directory during testing can be safely deleted to keep your workspace clean.

### Links
[Model at Google Drive](https://drive.google.com/file/d/1sXNnKMDgU1DSUlHebjcnBVBKRlH_Y1wL/view?usp=sharing)
