Configuration and Licensing Guide for Imaged SDK

1. Configuration Options

The Imaged SDK uses configuration files to manage various settings. The SDK looks for configuration files in two locations:

~/.imaged/options.json
~/options.json

If both files exist, the SDK will load both, with ~/options.json taking precedence. This means that any keys defined in options.json will override the same keys from imaged/options.json. This allows for a system-wide configuration (imaged/options.json) that can be overridden by user-specific settings (options.json).
If neither file exists, don't worry - the SDK will use default values and log a message about the missing files.

Key configuration options include:
- Paths to various AI models (e.g., for denoising, upscaling, text embedding)
- Inference settings (provider, thread counts)
- Custom values for your application (booleans, integers, doubles, strings)

You can access and modify these settings programmatically:

```cpp
imaged::SDK::AI ai;
auto &config = ai.getOptions();

// Get a value (with a default if not set)
bool exampleBool = config.getValue<bool>("example.bool", false);

// Set a value
config.set("inference.provider", "gpu");
```

2. Licensing System

The SDK uses a license system to manage access to its features. The license is represented by a JWT (JSON Web Token) string.

To set the license in your code:

```cpp
imaged::SDK::AI ai;
auto &config = ai.getOptions();

std::string licenseToken = "your_license_token_here";
config.set("license", licenseToken);
```

After setting the license, you can check its status:

```cpp
bool isLicensed = ai.isLicensed();
time_t expirationDate = ai.getExpirationDate();

if (isLicensed) {
    std::cout << "SDK is licensed. Expiration date: " << ctime(&expirationDate);
} else {
    std::cout << "SDK is not licensed or license is invalid." << std::endl;
}
```

Important notes about licensing:
- A valid license will make isLicensed() return true and getExpirationDate() return a future date.
- An invalid license will make isLicensed() return false and getExpirationDate() return 0.
- You can change the license at runtime. Setting an invalid license will immediately revoke access to licensed features.
- The SDK logs the license expiration date when you set a license.

3. Best Practices

- Store sensitive information like license tokens securely, not in plain text files.
- Check the license status before using features that require a license.
- Handle cases where the license might expire during your application's runtime.
- Regularly check for SDK updates, as licensing and configuration systems may be enhanced over time.

For any issues with configuration or licensing, please check our documentation or contact our support team.