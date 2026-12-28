# ecommerce-conversion-funnel-analysis
I analyzed 4 million e-commerce events to find where shoppers stopped progressing through the view → cart → purchase funnel. The project uses the first 2 million events from each monthly file for October and November 2019.

Using Python and pandas, I grouped events by user and session, classified sessions by the events they contained, and compared the two months. I used Matplotlib and Seaborn to visualize how funnel patterns varied by price range, product category, and brand.

About 92% of the analyzed sessions contained product views only, with no recorded cart additions or purchases. View-only sessions dominated in both months, even though funnel patterns varied across product segments. The event logs show where shoppers stopped progressing, while the reasons for that drop-off remain open.
