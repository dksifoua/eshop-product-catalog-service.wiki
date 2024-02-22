# Database Design

## Requirements

The product catalog service is a critical component of the eshop online store. It serves as the backbone for displaying products and their details to customers' user interface. To make this service effective, we need to comply to some requirements:

**Functional requirements**

- **Flexibility:** he product catalog service should accommodate different types of products, including simple, configurable, bundled, and virtual products, each with its own set of attributes.
- **Product attributes:** The catalog should support a wide range of product attributes (e.g., size, color, material) to provide detailed information to customers.
- **Product Variants:** For products with multiple options (e.g., sizes, colors), the catalog should support variants or SKUs to manage inventory and pricing for each combination.
- **Categories and Taxonomies:** Products should be organized into categories and subcategories, with the ability to create custom taxonomies for better organization and navigation.
- **Multi-language and Multi-currency:** For global online stores, the catalog should support multiple languages and currencies.

**Non functional requirements**

- **Scalability:** The product catalog service should be able to handle a growing number of products and categories as the store expands.
- **Performance:** The product catalog service should be optimized for fast loading times, especially when handling large amounts of data or high traffic.
- **Security:** The product catalog service should ensure data security and privacy, protecting sensitive information and complying with relevant regulations.
- **High availability:** The product catalog service should be highly available to operate 24/7 and serve customers globally.
- **SEO Optimization:** The product catalog service should be optimized for search engines, with SEO-friendly URLs, meta tags, and structured data for products.

## Database Engine Choice

**SQL**

- **MySQL:**
- **Postgres:**

**NoSQL**

- **Mongodb:**
- **Apache Cassandra:**

## Data Model

![eshop-catalog](https://github.com/dksifoua/eshop-catalog-service/assets/26673598/9018c469-5295-4799-a06e-b6c8f8635934)
