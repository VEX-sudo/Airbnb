# 🏠 Airbnb-dashboard

## Recommended Structure and Order

### 1. Project Title / Headline

🏠 **Airbnb Analytics: Global Short-Term Rental Insights Dashboard**

A dynamic, interactive data visualization tool built to explore Airbnb listings—focusing on pricing, availability, room types, neighbourhoods, host activity, and customer reviews.

### 2. Short Description / Purpose

The Airbnb Analytics Dashboard is a visually engaging and analytical Power BI report designed to help users explore and compare Airbnb listings across different locations. The dashboard focuses on key factors such as listing prices, room types, neighbourhood distribution, availability, host activity, and customer reviews.

This tool is intended for use by Airbnb hosts, property managers, travel analysts, tourism businesses, and data-driven decision-makers who want to understand rental market trends and identify opportunities in the short-term accommodation market.

### 3. Tech Stack

The dashboard was built using the following tools and technologies:<br>
• 📊 **Power BI Desktop** – Main data visualization platform used for report creation.<br>
• 📂 **Power Query** – Data transformation and cleaning layer used for reshaping and preparing the Airbnb data.<br>
• 🧠 **DAX (Data Analysis Expressions)** – Used for calculated measures, KPIs, dynamic visuals, and conditional logic.<br>
• 📝 **Data Modeling** – Relationships established among relevant Airbnb data fields to enable filtering, aggregation, and interactive analysis.<br>
• 📁 **File Format** – `.pbix` for development and `.png` for dashboard previews.

### 4. Data Source

**Source:** Airbnb listings dataset.

The dataset contains information about Airbnb properties, including listing location, neighbourhood, room type, price, minimum nights, availability, number of reviews, reviews per month, host information, and other property-level attributes.

The data was cleaned and transformed using Power Query before being modeled and visualized in Power BI.

### 5. Features / Highlights

• **Business Problem**

The short-term rental market contains a large number of listings with significant differences in pricing, location, room type, availability, and customer demand.

For hosts, travelers, and market analysts, it can be difficult to quickly identify:

Which neighbourhoods have the highest number of listings?

Which areas have the highest average prices?

What room types are most popular?

Which hosts have the largest number of listings?

How does price vary across different neighbourhoods?

Which properties or areas receive the most customer reviews?

These questions can be difficult to answer efficiently using raw Airbnb data.

• **Goal of the Dashboard**

To deliver an interactive visual tool that:

Enables users to explore Airbnb listings across different locations.

Helps identify pricing and availability trends.

Supports hosts and property managers in understanding market competition.

Allows users to compare neighbourhoods and room types.

Uncovers patterns in reviews, demand, and host activity.

Supports data-driven decisions in the short-term rental and tourism market.

• **Walkthrough of Key Visuals**

* **Key KPIs (Top Left)**
  Displays important Airbnb metrics such as:

  * Total number of listings
  * Average listing price
  * Total reviews
  * Average availability
  * Number of hosts
  * Average reviews per month

* **Neighbourhood / Location Filter Panel**
  Interactive slicers allow users to filter the dashboard based on neighbourhood, location, room type, or other relevant listing attributes.

* **Listings by Neighbourhood (Bar Chart)**
  Ranks neighbourhoods according to the number of Airbnb listings. This helps identify areas with high concentrations of short-term rental properties.

* **Average Price by Neighbourhood (Bar/Column Chart)**
  Compares average Airbnb prices across different neighbourhoods to identify premium and more affordable locations.

* **Room Type Analysis**
  Shows the distribution of listings across room categories such as:

  * Entire home/Apartment
  * Private room
  * Shared room
  * Hotel room

This helps identify which accommodation types dominate the Airbnb market.

* **Price vs. Reviews / Availability**
  Visualizes the relationship between listing prices, customer reviews, and availability to identify potential patterns in demand and pricing.

* **Top Hosts / Host Activity**
  Highlights hosts with the largest number of listings, helping identify highly active hosts and areas with concentrated property management activity.

* **Reviews Analysis**
  Displays review-related metrics to understand customer engagement and identify listings or neighbourhoods receiving higher levels of guest feedback.

• **Business Impact & Insights**

**Pricing Optimization:** Hosts can compare average prices across neighbourhoods and adjust their pricing strategies based on market conditions.

**Market Opportunity:** Property managers and investors can identify neighbourhoods with strong listing activity and potential opportunities.

**Competitive Analysis:** Hosts can understand how their properties compare with other listings based on price, room type, availability, and reviews.

**Customer Insights:** Review patterns can help identify popular areas and accommodation types preferred by travelers.

**Location Strategy:** Tourism businesses and property investors can use neighbourhood-level insights to understand rental market concentration and demand.

**Data-Driven Decision Making:** The dashboard transforms raw Airbnb listing data into actionable insights that can support strategic decisions.

### 6. Screenshots / Demos

Show what the dashboard looks like.

Example:

![Airbnb Dashboard Preview](https://github.com/VEX-sudo/Airbnb/blob/main/Snapshort%20of%20Airbnb%20report.png)

---

> **Note:** If the `.pbix` file is larger than GitHub's normal file-size limit, use **Git LFS** or provide the Power BI file through an external download location while keeping the dashboard screenshots and README in GitHub.
