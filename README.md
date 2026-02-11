# Data Faker

Generate realistic fake data for testing and development.

## Installation

```bash
npm install data-faker
```

## Quick Start

```typescript
import { faker, createBatch } from 'data-faker';

// Single values
faker.person.name();        // "John Smith"
faker.internet.email();     // "john.smith@example.com"
faker.phone.number();       // "+1 (555) 123-4567"
faker.address.city();       // "New York"

// Create batch
const users = createBatch(100, () => ({
  id: faker.string.uuid(),
  name: faker.person.fullName(),
  email: faker.internet.email(),
  avatar: faker.image.avatar(),
  createdAt: faker.date.past(),
}));
```

## Categories

- **Person**: name, gender, age, birthday
- **Internet**: email, username, password, url, ip
- **Address**: street, city, country, zipCode, coordinates
- **Phone**: number, IMEI
- **Company**: name, catchPhrase, industry
- **Finance**: account, creditCard, currency, bitcoin
- **Date**: past, future, recent, between
- **Image**: avatar, url, dataUri
- **Lorem**: words, sentences, paragraphs

## Localization

```typescript
import { faker } from 'data-faker/locale/zh_CN';

faker.person.name(); // "张三"
faker.address.city(); // "北京"
```

## Seeded Generation

```typescript
faker.seed(12345);
// Same seed = same data every time
```

## License

MIT