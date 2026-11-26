# Razorpay Backend Integration

Minimal backend with Razorpay order creation and callback signature verification.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Configure environment variables:
Copy `.env.example` to `.env` and fill in your Razorpay credentials.
```bash
cp .env.example .env
```

3. Start the server:
```bash
npm start
```

## API Endpoints

### 1. Create Order
- **Endpoint:** `POST /create-order`
- **Body:**
```json
{
  "amount": 500,
  "currency": "INR",
  "receipt": "receipt_123"
}
```

### 2. Verify Payment
- **Endpoint:** `POST /verify-payment`
- **Body:**
```json
{
  "razorpay_order_id": "order_xyz",
  "razorpay_payment_id": "pay_abc",
  "razorpay_signature": "generated_signature"
}
```
