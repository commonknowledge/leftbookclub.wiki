### Migrating data from the old system

1. From the django admin app, use the "import" modeladmin action for the `app.user` model
2. Shell into the server (`fly ssh console && cd app`)
3. Run the following migration script, accessed through the virtualenv:

```bash
poetry run python manage.py sync_legacy_users_with_stripe
```

4. Run the following SQL command to generate a profile of gifts given and received, and export as CSV

```
SELECT
    g.id as "gift_id",
    g.code as "gift_code",
    us.user_id as "giving_user_id",
    gifters.email as "giving_user_email",
    giftsub.stripe_id as "giving_sub",
    giftsub.stripe_status as "giving_stripe_status",
    g.email as "initial_recipient_email",
    recipients.id as "recipient_user_id_matching_gift_email",
    recipientsub.stripe_id as "follow_up_recipient_sub",
    recipientsub.stripe_status
FROM gifts g
LEFT JOIN user_subscription us ON us.id = g.user_subscription_id
LEFT JOIN users recipients ON recipients.email = g.email
LEFT JOIN users gifters ON gifters.id = us.user_id
LEFT JOIN subscriptions giftsub ON giftsub.user_id = us.user_id
LEFT JOIN subscriptions recipientsub ON recipientsub.user_id = recipients.id
ORDER BY giftsub.stripe_status, g.id;
```

5. Import this CSV into the `app.LegacyGifts` model via the django admin panel. *The gifts will be immediately processed.*

## CMS and ecosystem setup

1. Enable webhooks on Stripe dashboard, pointed to `/webhooks/stripe`, to relay Stripe events
2. Perform a full initial download of Stripe data to populate the dj-stripe tables

```
  poetry run python manage.py djstripe_sync_models Product Subscription Coupon
```

3. In the CMS, configure `Membership Plans` and `Subscription Fees` pages. You can access them on the sidebar.
  Membership Plans (like "Solidarity Membership") can be offered to visitors to subscribe, with one or more underlying Stripe Product (e.g. classic or contemporary books) and one or more Subscription Fees (e.g. £4 per month, £40 per year). Currently, the cheapest, most frequent monthly and annual prices
  Plans can be displayed to visitors in a group of options (for example a plan picker page) and also via a full page for each plan.
4. Also in the CMS, configure `Shipping Zones`. More info on the wiki
4. Then configure the pre-created `app.HomePage`.
  Use the `layout` section to add a `MembershipPlanBlock` to display a list of membership options, with buttons that will take them through the signup process.
  Then use other blocks to create and update site copy. Other pages can be created in the same way using the `app.InformationPage`.
  There is also a `BlogIndexPage` which can be used to create and display a blog roll, with a simpler full text layout.
5. Configure Mailgun or another transactional ESP via the django-anymail package, which is configured in [`app.settings.production`](./app/settings/production.py).
6. Configure Shopify via its dashboard using the `SHOPIFY_APP_API_SECRET` and `SHOPIFY_PRIVATE_APP_PASSWORD`. There is a Private App configured for the LBC on left-book-club-shop.myshopify.com/admin that is used for the integration. However, Private Apps are no longer creatable and will likely be deprecated, so new integrations with Shopify will require creating a Custom App and [integrating via OAuth](https://github.com/Shopify/shopify_python_api).
7. Configure Mailchimp integration via Stripe webhooks, using a tool like Zapier or N8N. [More information and recommendations here.](https://github.com/commonknowledge/leftbookclub/issues/120#issuecomment-1114721244)