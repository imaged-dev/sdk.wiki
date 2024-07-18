#### Overview

The `imaged::SDK` provides advanced tools for image processing, including the ability to analyze road scenes using a road scene analyzer model. This guide explains how to configure, load, and use the road scene analyzer model within the SDK.

#### Configuration Options

The `ConfigurationOptions` class manages the settings required by the SDK, including the path to the road scene analyzer model. These settings can be loaded from JSON files and modified dynamically at runtime.

##### Setting Configuration Options

To use the road scene analyzer model, you need to specify the path to the model file in the configuration options. This can be done using the `set` method:

```cpp
imaged::SDK::AI ai;
auto &config = ai.getOptions();
config.loadOptions();

config.set("road.model", "../assets/unit_tests/models/yolop.onnx");
```

Here, `road.model` is the key representing the path to the road scene analyzer model file. Ensure that the path you provide points to the correct location of the model file on your system.

### Road Scene Analyzer Model

The road scene analyzer model is used to detect cars, drive areas, and lane lines in road scenes. Follow these steps to configure, load, and use the road scene analyzer model.

##### Setting the Road Scene Analyzer Model Path

```cpp
config.set("road.model", "../assets/unit_tests/models/yolop.onnx");
```

##### Loading the Road Scene Analyzer Model

```cpp
ai.loadModel(imaged::SDK::ModelType::road);
```

##### Running Road Scene Analysis

With the road scene analyzer model loaded, you can now run inference to analyze road scenes. The `roadAnalyzer` method is used for this purpose:

```cpp
imaged::SDK::Image input;
bool success = input.load("../assets/unit_tests/images/yolop.jpg");
if (!success) {
    printf("failed to load ../assets/unit_tests/images/yolop.jpg\n");
}

std::vector<imaged::SDK::BoundaryBox> carBoxes;
imaged::SDK::Segment driveArea;
imaged::SDK::Segment laneLine;
auto response = ai.roadAnalyzer(input, carBoxes, driveArea, laneLine);
if (response.error) {
    printf("failed to analyze road scene %s\n", response.message.c_str());
} else {
    // Save the results
    input.save("../assets/unit_tests/images/outputs/yolop_det.jpg");
    driveArea.labelImage.save("../assets/unit_tests/images/outputs/yolop_da.jpg");
    laneLine.labelImage.save("../assets/unit_tests/images/outputs/yolop_ll.jpg");

    // Merge results and save
    cv::Mat img_merge = imageToMat(input);
    cv::Mat color_seg = imageToMat(driveArea.visualizationImage) + imageToMat(laneLine.visualizationImage);
    cv::addWeighted(img_merge, 0.5, color_seg, 0.5, 0., img_merge);
    cv::imwrite("../assets/unit_tests/images/outputs/yolop_merge.jpg", img_merge);
}
```

In this example:
- An input image is loaded and passed to the `roadAnalyzer` method.
- The method returns a `Response` object containing an error code and a message.
- If the road scene analysis is successful, the resulting images for detection, drive area, and lane line segmentation are saved.

##### Unloading the Road Scene Analyzer Model

```cpp
ai.unloadModel(imaged::SDK::ModelType::road);
```

### Example Usage

Here’s a complete example demonstrating the setup, loading, and inference process for the road scene analyzer model:

```cpp
int main(int argc, char **argv) {
    imaged::SDK::AI ai;
    auto &config = ai.getOptions();
    config.loadOptions();

    config.set("road.model", "../assets/unit_tests/models/yolop.onnx");

    ai.loadModel(imaged::SDK::ModelType::road);

    imaged::SDK::Image input;
    bool success = input.load("../assets/unit_tests/images/yolop.jpg");
    if (!success) {
        printf("failed to load ../assets/unit_tests/images/yolop.jpg\n");
    } else {
        std::vector<imaged::SDK::BoundaryBox> carBoxes;
        imaged::SDK::Segment driveArea;
        imaged::SDK::Segment laneLine;
        auto response = ai.roadAnalyzer(input, carBoxes, driveArea, laneLine);
        if (response.error) {
            printf("failed to analyze road scene %s\n", response.message.c_str());
        } else {
            // Save the results
            input.save("../assets/unit_tests/images/outputs/yolop_det.jpg");
            driveArea.labelImage.save("../assets/unit_tests/images/outputs/yolop_da.jpg");
            laneLine.labelImage.save("../assets/unit_tests/images/outputs/yolop_ll.jpg");

            // Merge results and save
            cv::Mat img_merge = imageToMat(input);
            cv::Mat color_seg = imageToMat(driveArea.visualizationImage) + imageToMat(laneLine.visualizationImage);
            cv::addWeighted(img_merge, 0.5, color_seg, 0.5, 0., img_merge);
            cv::imwrite("../assets/unit_tests/images/outputs/yolop_merge.jpg", img_merge);
        }
    }

    ai.unloadModel(imaged::SDK::ModelType::road);

    return 0;
}
```

### Conclusion

The `imaged::SDK` provides comprehensive tools for analyzing road scenes using the road scene analyzer model. By setting the appropriate configuration options, loading the model, and running inference, you can leverage these powerful features in your applications. This functionality is essential for applications that require accurate road scene analysis, such as autonomous driving systems, traffic monitoring, and safety analysis tools.

### Links
[Model at Google Drive](https://drive.google.com/file/d/1_2fywzGv33-Hxm1dAC0c7snvC5lqLZ7c/view?usp=sharing)