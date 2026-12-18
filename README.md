# QBit: Customizable Table Views
[![Build Status](https://dl.circleci.com/status-badge/img/gh/Kingsrook/qbit-customizable-table-views/tree/develop.svg?style=svg)](https://circleci.com/gh/Kingsrook/qbit-customizable-table-views)
[![Maven Central](https://img.shields.io/maven-central/v/com.kingsrook.qbits/qbit-customizable-table-views.svg)](https://central.sonatype.com/namespace/com.kingsrook.qbits)
[![Java](https://img.shields.io/badge/java-21+-blue.svg)](https://adoptium.net/)
[![License](https://img.shields.io/badge/license-Apache%202.0-green.svg)](LICENSE)

**Local build candidate** 0.7.0-RC.1 uses Java 21, QQQ 4.3.0-RC.1 and `qbit-build-parent` 3.0.0-RC.1. The dependency example assumes the candidate is installed locally. Publishing is disabled.

**QBit Customizable Table Views** provides table personalization capabilities for QQQ applications, allowing users to customize which fields and widgets they see based on their roles and permissions.

## 🚀 What Makes This QBit Different?

**Role-Based Table Customization** - This QBit enables fine-grained control over table presentation without modifying application code. Users see different fields and widgets based on their assigned roles, providing a personalized experience while maintaining security and data integrity.

## 🔓 Open Source & Full Control

**This QBit is 100% open source** - you have complete ownership and control:

User-defined saved views for QQQ dashboard tables.

**For:** QQQ developers who want users to save and share custom table configurations  
**Status:** Local candidate

## Why This Exists

Different users need different views of the same data. Sales wants to see orders by region. Operations wants orders by status. Each applies different filters, sorts columns differently, and hides irrelevant fields.

This QBit lets users save these configurations as named views. Create a view, adjust columns and filters, save it, and switch between views instantly. Views can be private or shared with the team.

## Features

- **Saved Views** - Store filter, sort, and column configurations
- **Column Visibility** - Show/hide columns per view
- **Column Order** - Reorder columns with drag-and-drop
- **Filter Presets** - Save complex filter combinations
- **View Sharing** - Share views with roles or all users
- **Default Views** - Set a view as the default for a table

## Quick Start

### Prerequisites

- QQQ application using 4.3.0-RC.1
- QQQ dashboard deployed
- Database backend configured

### Installation

Add to your `pom.xml`:

```xml
<dependency>
    <groupId>com.kingsrook.qbits</groupId>
    <artifactId>qbit-customizable-table-views</artifactId>
    <version>0.7.0-RC.1</version>
</dependency>
```

### Register the QBit

```java
public class AppMetaProvider extends QMetaProvider {
    @Override
    public void configure(QInstance qInstance) {
        new CustomizableTableViewsQBit().configure(qInstance);
    }
}
```

### Enable for Tables

```java
new QTableMetaData()
    .withName("order")
    .withCustomViewsEnabled(true);
```

## Usage

### Dashboard Experience

Users interact with views through the dashboard:

1. Navigate to a table
2. Adjust columns, filters, and sorting
3. Click "Save View"
4. Name the view and set visibility (private/shared)
5. Switch views from the dropdown

### Programmatic View Creation

```java
new QSavedViewMetaData()
    .withName("pendingOrders")
    .withTable("order")
    .withLabel("Pending Orders")
    .withFilter(new QQueryFilter()
        .withCriteria("status", Operator.EQUALS, "pending"))
    .withColumns("orderNumber", "customerName", "total", "createdDate")
    .withSortBy("createdDate", SortOrder.DESC)
    .withSharedWithRoles("sales", "operations");
```

### Default Views

Set a view as the default for all users or specific roles:

```java
new QSavedViewMetaData()
    .withName("activeCustomers")
    .withTable("customer")
    .withIsDefault(true)
    .withFilter(new QQueryFilter()
        .withCriteria("status", Operator.EQUALS, "active"));
```

### View Inheritance

Create views that extend others:

```java
new QSavedViewMetaData()
    .withName("myPendingOrders")
    .withExtendsView("pendingOrders")
    .withAdditionalFilter(new QQueryFilter()
        .withCriteria("assignedToUserId", Operator.EQUALS, "${currentUserId}"));
```

## Configuration

The QBit creates these tables:

| Table | Purpose |
|-------|---------|
| `saved_view` | View definitions |
| `saved_view_column` | Column configurations |
| `saved_view_share` | Sharing permissions |

### View Limits

```java
new CustomizableTableViewsQBit()
    .withMaxViewsPerUser(50)
    .withMaxSharedViewsPerTable(20);
```

## Project Status

Stable and production-ready.

### Roadmap

- View folders/categories
- View usage analytics
- Export/import view configurations

## Contributing

1. Fork the repository
2. Create a feature branch
3. Run tests: `mvn clean verify`
4. Submit a pull request

## License

Apache-2.0 - See [LICENSE](LICENSE) and [NOTICE](NOTICE).

## Build, install and use the QQQ 4.3 candidate

Use Java 21. Make sure Maven can resolve QQQ 4.3.0-RC.1, qbit-build-parent 3.0.0-RC.1 and any required sibling QBits.
Run `mvn -B install` from the repository root to test and install the candidate locally.
Add `com.kingsrook.qbits:qbit-customizable-table-views:0.7.0-RC.1` to a test application. The entry point is `com.kingsrook.qbits.customizabletableviews.CustomizableTableViewsQBitProducer`.

The release target is the Product tier of KofTwentyTwo standards 1.2.1. Certification is pending.
See [contribution guidelines](CONTRIBUTING.md) and [security reporting and support](SECURITY.md).
