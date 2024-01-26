### ApiResponseDeserializer.java

The ApiResponseDeserializer.java class is a utility for deserializing REST API responses into Java objects, while also handling status codes and headers if present in the response type.

```java
package utilities;

import com.fasterxml.jackson.databind.ObjectMapper;
import io.restassured.http.Header;
import io.restassured.http.Headers;
import io.restassured.response.Response;

import java.lang.reflect.Field;
import java.util.HashMap;
import java.util.Map;

public class ApiResponseDeserializer {

    public static <T> T deserializeResponse(Response response, Class<T> responseType) {
        ObjectMapper objectMapper = new ObjectMapper();
        Object jsonResponse = response.getBody().jsonPath().get();

        T responseObject;
        if (jsonResponse instanceof Map) {
            responseObject = objectMapper.convertValue(jsonResponse, responseType);
        } else {
            throw new IllegalArgumentException("Unsupported JSON structure");
        }

        // Set status code if responseType has a "statusCode" field
        setFieldIfExists(responseType, responseObject, "statusCode", response.getStatusCode());

        // Set headers if responseType has a "headers" field
        Map<String, String> headersMap = convertHeadersToMap(response.getHeaders());
        setFieldIfExists(responseType, responseObject, "headers", headersMap);

        return responseObject;
    }

    private static <T> void setFieldIfExists(Class<T> responseType, T responseObject, String fieldName, Object value) {
        try {
            Field field = responseType.getDeclaredField(fieldName);
            field.setAccessible(true);
            field.set(responseObject, value);
            field.setAccessible(false);
        } catch (NoSuchFieldException | IllegalAccessException e) {
            e.printStackTrace();
        }
    }

    private static Map<String, String> convertHeadersToMap(Headers headers) {
        Map<String, String> headersMap = new HashMap<>();
        for (Header header : headers) {
            headersMap.put(header.getName(), header.getValue());
        }
        return headersMap;
    }
}
```

### EndpointsConfig.java


EndpointsConfig.java is a class that loads API endpoint configurations from a JSON file and provides a method to retrieve specific endpoint details. 

```java
package utilities;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.io.IOException;
import java.io.InputStream;

public class EndpointsConfig {
    private static final String CONFIG_FILE = "endpoints.json";
    private static JsonNode jsonNode;

    static {
        try (InputStream inputStream = EndpointsConfig.class.getClassLoader().getResourceAsStream(CONFIG_FILE)) {
            ObjectMapper objectMapper = new ObjectMapper();
            jsonNode = objectMapper.readTree(inputStream);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    public static String getEndpoint(String key, String property) {
        JsonNode endpointNode = jsonNode.path(key).path(property);
        return endpointNode.asText();
    }
}
```

### DataLoader.java

DataLoader.java is a utility for loading data from JSON files, supporting complex data retrieval with nested structures and array indexing.

```java
// gradle dependencies in build.gradle
// implementation 'com.fasterxml.jackson.core:jackson-core:2.13.0'
// implementation 'com.fasterxml.jackson.core:jackson-databind:2.13.0'

package utilities;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.io.IOException;
import java.io.InputStream;

public class DataLoader {
    private static final String DATA_FOLDER = "data";
    private static ObjectMapper objectMapper = new ObjectMapper();

    public static String getData(String fileName, String keyWithIndexPath) {
        String filePath = DATA_FOLDER + "/" + fileName + ".json";
        try (InputStream inputStream = DataLoader.class.getClassLoader().getResourceAsStream(filePath)) {
            JsonNode customRootNode = objectMapper.readTree(inputStream);
            String[] keyParts = keyWithIndexPath.split("\\[|\\]|\\.");

            JsonNode currentNode = customRootNode;
            for (String keyPart : keyParts) {
                if (!keyPart.isEmpty()) {
                    if (currentNode.isArray() && keyPart.matches("\\d+")) {
                        int index = Integer.parseInt(keyPart);
                        if (index >= 0 && index < currentNode.size()) {
                            currentNode = currentNode.get(index);
                        } else {
                            throw new IllegalArgumentException("Array index out of bounds");
                        }
                    } else {
                        currentNode = currentNode.path(keyPart);
                    }
                }
            }

            return currentNode.isValueNode() ? currentNode.asText() : currentNode.toPrettyString();
        } catch (IOException e) {
            e.printStackTrace();
            return null;
        }
    }
}
```

### PropertyFileUtils.java

PropertyFileUtils.java is a utility class for loading properties from a configuration file, with support for environment-specific configurations based on the ENVIRONMENT system property.

```java
package utilities;

import java.io.FileInputStream;
import java.io.IOException;
import java.util.Properties;

public class PropertyFileUtils {
    private static final String DEFAULT_CONFIG_FILE_PATH = "src/main/resources/";

    public static String getProperty(String propertyName) {
        String env = System.getProperty("ENVIRONMENT");
        String configFile = getConfigFile(env);

        Properties properties = new Properties();
        try (FileInputStream fileInputStream = new FileInputStream(configFile)) {
            properties.load(fileInputStream);
            return properties.getProperty(propertyName);
        } catch (IOException e) {
            e.printStackTrace();
            throw new IllegalStateException("Could not load properties from file: " + configFile, e);
        }
    }

    private static String getConfigFile(String env) {
        if (env == null || env.isEmpty()) {
            return DEFAULT_CONFIG_FILE_PATH + "config.properties"; // Default config file
        } else {
            return DEFAULT_CONFIG_FILE_PATH + env + ".config.properties"; // Environment-specific config file
        }
    }
}
```

### ProductFetchResponseModel.java

ProductFetchResponseModel.java defines a model for the response received when fetching products, including product details such as name, description, price, and quantity.

```java
package models.response;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;
import lombok.Data;

import java.util.List;
import java.util.Map;

@Data
@JsonIgnoreProperties(ignoreUnknown = true)
public class ProductFetchResponseModel {
    private int statusCode;
    private Map<String, String> headers;
    private List<ProductModel> products;

    @Data
    @JsonIgnoreProperties(ignoreUnknown = true)
    public static class ProductModel {
        @JsonProperty("created_at")
        private String createdAt;

        private String name;
        private String description;
        private double price;
        private int quantity;
        private String id;

        @JsonProperty("category_id")
        private String categoryId;
    }
}

```

### CreateCartResponseModel.java

CreateCartResponseModel.java is a model for the response received upon creating a shopping cart, including fields like cart ID, user ID, and creation timestamp.

```java
package models.response;

import com.fasterxml.jackson.annotation.JsonProperty;
import lombok.Data;

import java.util.Map;

@Data
public class CreateCartResponseModel {
    private int statusCode;
    private Map<String, String> headers;
    @JsonProperty("cart_id")
    private String cartID;
    @JsonProperty("user_id")
    private String userID;
    @JsonProperty("created_at")
    private String createdAt;
}

```
### AddCartItemRequestModel.java

AddCartItemRequestModel.java represents the request model for adding an item to a cart, containing fields like product ID and quantity.

```java
package models.request;

import com.fasterxml.jackson.annotation.JsonProperty;
import lombok.Builder;
import lombok.Data;

@Data
@Builder
public class AddCartItemRequestModel {
    @JsonProperty("product_id")
    private String productID;
    private int quantity;
}

```

### AddItemToCartResponseModel.java

AddItemToCartResponseModel.java defines the response model received after adding an item to a cart, including details like cart item ID, cart ID, product ID, price, and quantity.

```java
package models.response;

import com.fasterxml.jackson.annotation.JsonProperty;
import lombok.Data;

import java.util.Map;

@Data
public class AddItemToCartResponseModel {
    private int statusCode;
    private Map<String, String> headers;
    @JsonProperty("cart_item_id")
    private String cartItemID;
    @JsonProperty("cart_id")
    private String cartID;
    @JsonProperty("product_id")
    private String productID;
    private long price;
    private int quantity;
}

```