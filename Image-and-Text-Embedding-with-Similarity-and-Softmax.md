#### Overview

The `imaged::SDK` provides advanced tools for image and text embedding, allowing users to extract features from images and text, compute similarities between them, and apply softmax to the similarity scores. This guide explains how to configure, load, and use the embedding models within the SDK.

#### Configuration Options

The `ConfigurationOptions` class manages the settings required by the SDK, including the paths to the image and text embedding models. These settings can be loaded from JSON files and modified dynamically at runtime.

##### Setting Configuration Options

To use the image and text embedding models, you need to specify the paths to the model files in the configuration options. This can be done using the `set` method:

```cpp
imaged::SDK::AI ai;
auto &config = ai.getOptions();
config.loadOptions();

config.set("text_embedder.model", "../assets/unit_tests/models/ViT-B-32-laion2b-s34b-b79k-textual.onnx");
config.set("image_embedder.model", "../assets/unit_tests/models/ViT-B-32-laion2b-s34b-b79k-visual.onnx");
```

Here, `text_embedder.model` and `image_embedder.model` are the keys representing the paths to the respective model files. Ensure that the paths you provide point to the correct locations of the model files on your system.

### Image and Text Embedding Models

The embedding models are used to extract features from images and text. Follow these steps to configure, load, and use the embedding models.

##### Setting the Embedding Model Paths

```cpp
config.set("text_embedder.model", "../assets/unit_tests/models/ViT-B-32-laion2b-s34b-b79k-textual.onnx");
config.set("image_embedder.model", "../assets/unit_tests/models/ViT-B-32-laion2b-s34b-b79k-visual.onnx");
```

##### Loading the Embedding Models

```cpp
ai.loadModel(imaged::SDK::ModelType::imageEmbedder);
ai.loadModel(imaged::SDK::ModelType::textEmbedder);
```

##### Running Embedding Inference

With the embedding models loaded, you can now run inference to extract features from images and text, compute similarities, and apply softmax to the similarity scores. Here’s how you can do it:

```cpp
imaged::SDK::Image image;
bool success = image.load("../assets/unit_tests/images/cat.jpg");
if (!success) {
    printf("failed to load ../assets/unit_tests/images/cat.jpg\n");
}

imaged::SDK::ResponseFeatures imageFeatures = ai.imageFeatures(image);
if (imageFeatures.error) {
    printf("failed to extract image features %s\n", imageFeatures.message.c_str());
}

imaged::SDK::ResponseFeatures catTextFeatures = ai.textFeatures("cat");
if (catTextFeatures.error) {
    printf("failed to extract text features for 'cat' %s\n", catTextFeatures.message.c_str());
}

imaged::SDK::ResponseFeatures dogTextFeatures = ai.textFeatures("dog");
if (dogTextFeatures.error) {
    printf("failed to extract text features for 'dog' %s\n", dogTextFeatures.message.c_str());
}

double similarityCat = ai.similarity(imageFeatures, catTextFeatures);
double similarityDog = ai.similarity(imageFeatures, dogTextFeatures);

std::cout << "similarity (image, cat): " << similarityCat << std::endl;
std::cout << "similarity (image, dog): " << similarityDog << std::endl;

std::vector<float> similarities = {
    static_cast<float>(similarityCat),
    static_cast<float>(similarityDog)
};

std::vector<float> softmaxSimilarities = ai.softmax(similarities);
printVector(softmaxSimilarities);
```

In this example:
- An image is loaded and its features are extracted using the `imageFeatures` method.
- Text features for the words "cat" and "dog" are extracted using the `textFeatures` method.
- The similarity between the image features and each set of text features is computed using the `similarity` method.
- The similarity scores are then passed through a softmax function to normalize them.

##### Unloading the Embedding Models

```cpp
ai.unloadModel(imaged::SDK::ModelType::imageEmbedder);
ai.unloadModel(imaged::SDK::ModelType::textEmbedder);
```

### Example Usage

Here’s a complete example demonstrating the setup, loading, and inference process for the image and text embedding models:

```cpp
int main(int argc, char **argv) {
    imaged::SDK::AI ai;
    auto &config = ai.getOptions();
    config.loadOptions();

    config.set("text_embedder.model", "../assets/unit_tests/models/ViT-B-32-laion2b-s34b-b79k-textual.onnx");
    config.set("image_embedder.model", "../assets/unit_tests/models/ViT-B-32-laion2b-s34b-b79k-visual.onnx");

    ai.loadModel(imaged::SDK::ModelType::imageEmbedder);
    ai.loadModel(imaged::SDK::ModelType::textEmbedder);

    imaged::SDK::Image image;
    bool success = image.load("../assets/unit_tests/images/cat.jpg");
    if (!success) {
        printf("failed to load ../assets/unit_tests/images/cat.jpg\n");
    } else {
        imaged::SDK::ResponseFeatures imageFeatures = ai.imageFeatures(image);
        if (imageFeatures.error) {
            printf("failed to extract image features %s\n", imageFeatures.message.c_str());
        } else {
            imaged::SDK::ResponseFeatures catTextFeatures = ai.textFeatures("cat");
            if (catTextFeatures.error) {
                printf("failed to extract text features for 'cat' %s\n", catTextFeatures.message.c_str());
            } else {
                imaged::SDK::ResponseFeatures dogTextFeatures = ai.textFeatures("dog");
                if (dogTextFeatures.error) {
                    printf("failed to extract text features for 'dog' %s\n", dogTextFeatures.message.c_str());
                } else {
                    double similarityCat = ai.similarity(imageFeatures, catTextFeatures);
                    double similarityDog = ai.similarity(imageFeatures, dogTextFeatures);

                    std::cout << "similarity (image, cat): " << similarityCat << std::endl;
                    std::cout << "similarity (image, dog): " << similarityDog << std::endl;

                    std::vector<float> similarities = {
                        static_cast<float>(similarityCat),
                        static_cast<float>(similarityDog)
                    };

                    std::vector<float> softmaxSimilarities = ai.softmax(similarities);
                    printVector(softmaxSimilarities);
                }
            }
        }
    }

    ai.unloadModel(imaged::SDK::ModelType::imageEmbedder);
    ai.unloadModel(imaged::SDK::ModelType::textEmbedder);

    return 0;
}
```

### Conclusion

The `imaged::SDK` provides comprehensive tools for extracting and comparing features from images and text using embedding models. By setting the appropriate configuration options, loading the models, and running inference, you can leverage these powerful features in your applications. This functionality is essential for applications that require advanced image and text analysis, such as search engines, recommendation systems, and content moderation tools.

### Links
[Textual Model at Google Drive](https://drive.google.com/file/d/1DAKiwVhwq7sBypU368DdaKbX9zGJ1UWH/view?usp=sharing)
[Visual Model at Google Drive](https://drive.google.com/file/d/1aueVZj8KibswxnLGMljt0Mz_6uoMLQhE/view?usp=sharing)