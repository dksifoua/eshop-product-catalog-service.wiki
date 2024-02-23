# Database Design

## Requirements

The product catalog service is a critical component of the eshop online store. It serves as the backbone for displaying products and their details to customers' user interface. To make this service effective, we need to comply to some requirements:

**Functional requirements**

- **Flexibility:** he product catalog service should accommodate different types of products, including simple, configurable, bundled, and virtual products, each with its own set of attributes.
- **Product Attributes:** The catalog should support a wide range of product attributes (e.g., size, color, material) to provide detailed information to customers.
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

| Database        | MySQL                                                                                        | Postgres                                                                                    | MongoDB                                                                                                  | Apache Cassandra                                                                                        |
|-----------------|----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Type            | RDBMS - Relational Database Management System                                                | ORDBMS - Object-Relational Database Management System                                       | NoSQL Document Database                                                                                  | NoSQL Wide-Column Store                                                                                 |
| Storage Engine  | Support multiple storage engines (eg. InnoDBn MyISAM)                                        | Single storage engine with support for advanced data types (eg. JSONB, arrays)              | WiredTiger (default), others available                                                                   | LSM-tree based                                                                                          |
| ACID Compliance | Yes                                                                                          | Yes                                                                                         | Yes (since version 4.0 with multi-document transactions                                                  | No (eventual consistency model)                                                                         |
| Scalability     | Vertical scalability is strong horizontal scalability is limited                             | Good vertical scalability, improving horizontal scalability through extensions like citus   | Excellent horizontal scalability with sharding                                                           | Excellent horizontal scalability and fault tolerance                                                    |
| Use Cases       | Web applications, e-commerce, content management system                                      | Geospatial databases, applications requiring complex queries, data analytics                | Big data applications, content management, real-time analytics                                           | Time-series data, high-scale applications, write-heavy workloads                                        |
| Pros            | Mature and widely used, good documentation, large community                                  | Advanced features (eg. full-text search, window functions), extensibility, strong community | Schema-less design, good performance for read-heavy applications, strong support for gepspatial data     | Linear scalability, high availability, distributed design                                               |
| Cons            | Limited horizontal scalability, performance can degrade with complex query on large datasets | Can be more resource-intensive than MySQL, complex configuration for optimal performance    | Limited transaction support compared to RDBMS, potential data consistency issues in sharded environments | Steep learning curve, complex data modeling, eventual consistency can be challenging for some use cases |

## Data Model

![eshop-catalog](https://github.com/dksifoua/eshop-catalog-service/assets/26673598/9018c469-5295-4799-a06e-b6c8f8635934)
