Several fields in the database use [PostgreSQL's JSON data type](https://www.postgresql.org/docs/current/static/datatype-json.html). These fields and their internal data structures are outlined below.

**Table of Contents**

- [Email Addresses](#email-addresses)
- [Phone Numbers](#phone-numbers)
- [URLs](#urls)

## Email Addresses

Email addresses (`email_addresses` in the database) are stored as an array of objects. Each object in this array contains the following key/value pairs:

```json
{
  "email_address": "email@example.com",
  "note": "Example email address note"
}
```

- `email_address` is a required String of any value (recommended format is `email@example.com`)
- `note` is an optional String of any value (e.g. "Customer Service")

## Phone Numbers

Phone numbers (`phone_numbers` in the database) are stored as an array of objects. Each object in this array contains the following key/value pairs:

```json
{
  "phone_number": "+1 (555) 555-5555",
  "phone_type": "voice",
  "dsn": false,
  "note": "Example phone number note"
}
```

- `phone_number` is a required String of any value (recommended format is `+1 (555) 555-5555`)
- `phone_type` is a required String of any value (recommended values are `voice` and `fax)
- `dsn` is a required Boolean
- `note` is an optional String of any value (e.g. "Customer Service")

## URLs


URLs (`phone_numbers` in the database) are stored as an array of objects. Each object in this array contains the following key/value pairs:

```json
{
  "url": "https://example.com",
  "note": "Example URL note"
}
```

- `url` is a required String of any value (recommended format is `https://example.com`)
- `note` is an optional String of any value (e.g. "Customer Service")