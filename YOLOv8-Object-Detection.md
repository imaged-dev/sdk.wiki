#### Overview

The `imaged::SDK` provides advanced tools for image processing, including the ability to perform object detection using the YOLOv8 model. This guide explains how to configure, load, and use the YOLOv8 model within the SDK.

#### Configuration Options

The `ConfigurationOptions` class manages the settings required by the SDK, including the path to the YOLOv8 model. These settings can be loaded from JSON files and modified dynamically at runtime.

##### Setting Configuration Options

To use the YOLOv8 model, you need to specify the path to the model file in the configuration options. This can be done using the `set` method:

```cpp
imaged::SDK::AI ai;
auto &config = ai.getOptions();
config.loadOptions();

config.set("yolov8.model", "../assets/unit_tests/models/yolov8.onnx");
```

Here, `yolov8.model` is the key representing the path to the YOLOv8 model file. Ensure that the path you provide points to the correct location of the model file on your system.

### YOLOv8 Object Detection Model

The YOLOv8 object detection model is used to detect objects in images. Follow these steps to configure, load, and use the YOLOv8 model.

##### Setting the YOLOv8 Model Path

```cpp
config.set("yolov8.model", "../assets/unit_tests/models/yolov8.onnx");
```

##### Loading the YOLOv8 Model

```cpp
ai.loadModel(imaged::SDK::ModelType::yolov8);
```

##### Running YOLOv8 Object Detection

With the YOLOv8 model loaded, you can now run inference to detect objects in images. The `yolov8` method is used for this purpose:

```cpp
imaged::SDK::Image input;
bool success = input.load("../assets/unit_tests/images/ob.jpg");
if (!success) {
    printf("failed to load ../assets/unit_tests/images/ob.jpg\n");
}

auto response = ai.yolov8(input);
if (response.error) {
    printf("failed to perform YOLOv8 detection %s\n", response.message.c_str());
} else {
    printf("size %zu\n", response.objects.size());
    for (size_t i = 0; i < response.objects.size(); ++i) {
        const auto &object = response.objects[i];
        printf("label: %s (%d)\n", object.label.c_str(), object.id);
        std::string path = "../assets/unit_tests/images/outputs/masks/ob_" + std::to_string(i) + ".jpg";
        object.mask.save(path);
        printf("score %f id %d\n", object.score, object.id);
        printf("y %d x %d w %d h %d\n", object.boundingBox.y, object.boundingBox.x, object.boundingBox.width, object.boundingBox.height);
    }
}
```

In this example:
- An input image is loaded and passed to the `yolov8` method.
- The method returns a `Response` object containing an error code and a message.
- If the YOLOv8 detection is successful, the detected objects and their masks are saved to the specified path.

##### Unloading the YOLOv8 Model

```cpp
ai.unloadModel(imaged::SDK::ModelType::yolov8);
```

### Example Usage

Here’s a complete example demonstrating the setup, loading, and inference process for the YOLOv8 model:

```cpp
int main(int argc, char **argv) {
    imaged::SDK::AI ai;
    auto &config = ai.getOptions();
    config.loadOptions();

    config.set("yolov8.model", "../assets/unit_tests/models/yolov8.onnx");

    ai.loadModel(imaged::SDK::ModelType::yolov8);

    imaged::SDK::Image input;
    bool success = input.load("../assets/unit_tests/images/ob.jpg");
    if (!success) {
        printf("failed to load ../assets/unit_tests/images/ob.jpg\n");
    } else {
        auto response = ai.yolov8(input);
        if (response.error) {
            printf("failed to perform YOLOv8 detection %s\n", response.message.c_str());
        } else {
            printf("size %zu\n", response.objects.size());
            for (size_t i = 0; i < response.objects.size(); ++i) {
                const auto &object = response.objects[i];
                printf("label: %s (%d)\n", object.label.c_str(), object.id);
                std::string path = "../assets/unit_tests/images/outputs/masks/ob_" + std::to_string(i) + ".jpg";
                object.mask.save(path);
                printf("score %f id %d\n", object.score, object.id);
                printf("y %d x %d w %d h %d\n", object.boundingBox.y, object.boundingBox.x, object.boundingBox.width, object.boundingBox.height);
            }
        }
    }

    ai.unloadModel(imaged::SDK::ModelType::yolov8);

    return 0;
}
```

### Conclusion

The `imaged::SDK` provides comprehensive tools for detecting objects in images using the YOLOv8 model. By setting the appropriate configuration options, loading the model, and running inference, you can leverage these powerful features in your applications. This functionality is essential for applications that require accurate object detection, such as surveillance systems, autonomous driving, and image analysis tools.

### Links
[Model at Google Drive](https://drive.google.com/file/d/1Nzz_IiW_UVHHzlPcRm6Sx1uwyz3Osy_E/view?usp=sharing)
