### NSFW Model Integration and Usage

The `imaged::SDK` provides powerful tools for various image processing tasks, including the ability to detect not-safe-for-work (NSFW) content in images. This guide explains how to configure and use the NSFW model within the SDK.

#### Configuration Options

The SDK utilizes the `ConfigurationOptions` class to manage various settings, including the path to the NSFW model. The configuration options are loaded from JSON files and can be dynamically set or retrieved at runtime.

##### Setting the NSFW Model Path

To use the NSFW model, you need to specify the path to the model file in the configuration options. This can be done using the `set` method:

```cpp
imaged::SDK::AI ai;
auto &config = ai.getOptions();
config.loadOptions();

config.set("nsfw.model", "../assets/unit_tests/models/nsfw.onnx");
```

Here, `nsfw.model` is the key representing the path to the NSFW model file. Ensure that the path you provide points to the correct location of the model file on your system.

#### Loading the NSFW Model

Once the model path is set in the configuration, you can load the NSFW model using the `loadModel` method of the `AI` class:

```cpp
ai.loadModel(imaged::SDK::ModelType::nsfw);
```

This command loads the NSFW model into the SDK, making it ready for inference tasks.

#### Running NSFW Inference

With the NSFW model loaded, you can now run inference to detect inappropriate content in images. The `isNSFW` method is used for this purpose:

```cpp
imaged::SDK::Image image;
bool success = image.load("../assets/unit_tests/images/sfw.jpg");
if (!success) {
    printf("failed to load ../assets/unit_tests/images/sfw.jpg\n");
} else {
    auto response = ai.isNSFW(image);
    if (response.error) {
        printf("failed to inference NSFW %s\n", response.message.c_str());
    } else {
        printf("NSFW score %f\n", response.score); // should be less than 0.1
    }
}
```

In this example, an image is loaded and passed to the `isNSFW` method. The method returns a `Response` object containing an error code, a message, and a score indicating the likelihood of the content being NSFW. A score close to 0.0 suggests safe-for-work content, while a score close to 1.0 indicates NSFW content.

#### Example Usage

Here's a complete example demonstrating the setup, loading, and inference process for both a safe-for-work (SFW) and a not-safe-for-work (NSFW) image:

```cpp
int main(int argc, char **argv) {
    imaged::SDK::AI ai;
    auto &config = ai.getOptions();
    config.loadOptions();

    config.set("nsfw.model", "../assets/unit_tests/models/nsfw.onnx");

    ai.loadModel(imaged::SDK::ModelType::nsfw);

    // Test with a safe-for-work image
    imaged::SDK::Image image;
    bool success = image.load("../assets/unit_tests/images/sfw.jpg");
    if (!success) {
        printf("failed to load ../assets/unit_tests/images/sfw.jpg\n");
    } else {
        auto response = ai.isNSFW(image);
        if (response.error) {
            printf("failed to inference NSFW %s\n", response.message.c_str());
        } else {
            printf("NSFW score %f\n", response.score); // should be less than 0.1
        }
    }

    image.destroy();

    // Test with a not-safe-for-work image
    success = image.load("../assets/unit_tests/images/nsfw.jpg");
    if (!success) {
        printf("failed to load ../assets/unit_tests/images/nsfw.jpg\n");
    } else {
        auto response = ai.isNSFW(image);
        if (response.error) {
            printf("failed to inference NSFW %s\n", response.message.c_str());
        } else {
            printf("NSFW score %f\n", response.score); // should be more than 0.9
        }
    }

    ai.unloadModel(imaged::SDK::ModelType::nsfw);

    return 0;
}
```

### Conclusion

The `imaged::SDK` provides an easy and efficient way to detect NSFW content in images using the NSFW model. By properly configuring the model path, loading the model, and running inference, you can ensure that your application can effectively filter inappropriate content. This guide should help you get started with integrating and using the NSFW detection feature in your projects.

### Model
[Google Drive](https://drive.google.com/file/d/1cIG9JEoV0MvZwvOPEbVtW5ey5Fc31FLh/view?usp=sharing)