# OnGoPool Netlify Functions

This directory contains serverless functions for the OnGoPool carpool application, designed to run on Netlify's platform.

## Functions Overview

### Payment Processing Functions

#### 1. `stripe-payment-intents.ts`
Handles Stripe payment operations including:
- **Create Payment Intent**: Authorization holds for ride requests
- **Capture Payment**: Convert authorization to charge when driver accepts
- **Cancel Payment**: Void authorization when ride is rejected or times out
- **Refund Payment**: Process refunds for completed payments
- **Get Payment Status**: Retrieve payment intent details

**Endpoints:**
- `POST /.netlify/functions/stripe-payment-intents` - Create payment intent
- `POST /.netlify/functions/stripe-payment-intents/capture` - Capture authorized payment
- `POST /.netlify/functions/stripe-payment-intents/cancel` - Cancel authorization
- `POST /.netlify/functions/stripe-payment-intents/refunds` - Create refund
- `GET /.netlify/functions/stripe-payment-intents/{payment_intent_id}` - Get status

#### 2. `paypal-payment-intents.ts` 
Handles PayPal payment operations including:
- **Create PayPal Order**: Authorization or direct capture
- **Capture PayPal Payment**: Complete authorized payments
- **Cancel PayPal Order**: Void authorizations or cancel orders
- **Refund PayPal Payment**: Process PayPal refunds
- **Get PayPal Order**: Retrieve order details

**Endpoints:**
- `POST /.netlify/functions/paypal-payment-intents` - Create PayPal order
- `POST /.netlify/functions/paypal-payment-intents/capture` - Capture payment
- `POST /.netlify/functions/paypal-payment-intents/cancel` - Cancel order/auth
- `POST /.netlify/functions/paypal-payment-intents/refunds` - Create refund
- `GET /.netlify/functions/paypal-payment-intents/{order_id}` - Get order details

#### 3. `stripe-customers.ts`
Manages Stripe customers and payment methods:
- **Customer Management**: Create, update, delete customers
- **Payment Method Storage**: Save and manage payment methods
- **Billing Details**: Update customer billing information

#### 4. `payment-methods.ts`
Unified payment method management for both Stripe and PayPal:
- **Save Payment Methods**: Store user payment preferences
- **List Payment Methods**: Retrieve user's saved methods
- **Update Payment Methods**: Modify saved payment details
- **Delete Payment Methods**: Remove saved payment methods
- **Setup Intents**: Create setup intents for saving cards

**Endpoints:**
- `POST /.netlify/functions/payment-methods` - Save payment method
- `GET /.netlify/functions/payment-methods/list?user_id=xxx` - List methods
- `PUT /.netlify/functions/payment-methods` - Update payment method
- `DELETE /.netlify/functions/payment-methods` - Delete payment method
- `POST /.netlify/functions/payment-methods/setup-intent` - Create setup intent

#### 5. `stripe-webhooks.ts`
Handles Stripe webhook events for:
- **Payment Status Updates**: Real-time payment notifications
- **Customer Events**: Customer creation/update notifications
- **Subscription Events**: Future subscription management
- **Dispute Handling**: Chargeback and dispute notifications

### Database & Admin Functions

#### 6. `supabase-proxy.ts`
Provides secure server-side database access with service role permissions:
- **Database Queries**: Execute queries with elevated permissions
- **Admin Operations**: User management and analytics
- **Bulk Operations**: Process large datasets safely
- **Health Checks**: Monitor database connectivity

**Endpoints:**
- `POST /.netlify/functions/supabase-proxy` - Execute database query
- `POST /.netlify/functions/supabase-proxy/admin` - Admin operations
- `GET /.netlify/functions/supabase-proxy/health` - Health check

## Environment Variables

### Required Environment Variables

```bash
# Stripe Configuration
STRIPE_SECRET_KEY=sk_test_or_live_your_stripe_secret_key
STRIPE_PUBLISHABLE_KEY=pk_test_or_live_your_stripe_publishable_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret

# PayPal Configuration
PAYPAL_CLIENT_ID=your_paypal_client_id
PAYPAL_CLIENT_SECRET=your_paypal_client_secret
VITE_PAYPAL_SANDBOX_MODE=false  # Set to 'true' for sandbox mode

# Supabase Configuration
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# Application Configuration
URL=https://your-app-domain.netlify.app  # Your deployed app URL
```

### Security Configuration

#### Production Environment Variables
```bash
# Production Stripe (Replace test keys)
STRIPE_SECRET_KEY=sk_live_your_production_stripe_secret
STRIPE_PUBLISHABLE_KEY=pk_live_your_production_stripe_publishable

# Production PayPal (Replace sandbox credentials)
PAYPAL_CLIENT_ID=your_production_paypal_client_id
PAYPAL_CLIENT_SECRET=your_production_paypal_client_secret
VITE_PAYPAL_SANDBOX_MODE=false

# Production Database (Use production Supabase project)
VITE_SUPABASE_URL=https://your-production-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your_production_service_role_key
```

## Deployment

### Automatic Deployment
Functions are automatically deployed when you push to your main branch with the existing `netlify.toml` configuration.

### Manual Deployment
```bash
# Install dependencies
cd netlify/functions
npm install

# Build TypeScript
npm run build

# Deploy to Netlify
npm run deploy
```

### Development
```bash
# Local development with Netlify CLI
npm run dev

# This starts local functions at:
# http://localhost:8888/.netlify/functions/function-name
```

## API Usage Examples

### Create Payment Intent (Stripe)
```javascript
const response = await fetch('/.netlify/functions/stripe-payment-intents', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    amount: 25.50,
    currency: 'cad',
    capture_method: 'manual',
    booking_id: 123,
    user_id: 'user-uuid'
  })
});

const result = await response.json();
console.log('Client Secret:', result.data.client_secret);
```

### Create PayPal Order
```javascript
const response = await fetch('/.netlify/functions/paypal-payment-intents', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    amount: 25.50,
    currency: 'CAD',
    intent: 'AUTHORIZE',
    booking_id: 123,
    user_id: 'user-uuid'
  })
});

const result = await response.json();
console.log('PayPal Order:', result.data.order);
```

### Save Payment Method
```javascript
const response = await fetch('/.netlify/functions/payment-methods', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    user_id: 'user-uuid',
    type: 'stripe',
    stripe_payment_method_id: 'pm_1234567890',
    is_default: true
  })
});
```

### Database Query via Proxy
```javascript
const response = await fetch('/.netlify/functions/supabase-proxy', {
  method: 'POST',
  headers: { 
    'Content-Type': 'application/json',
    'Authorization': 'Bearer your-api-key'
  },
  body: JSON.stringify({
    operation: 'select',
    table: 'users',
    select: 'id, display_name, email',
    filters: [
      {
        column: 'status',
        operator: 'eq',
        value: 'active'
      }
    ],
    limit: 10
  })
});
```

## Error Handling

All functions return standardized error responses:

```javascript
{
  "success": false,
  "error": "Detailed error message",
  "timestamp": "2024-03-15T10:30:00.000Z",
  "statusCode": 400
}
```

### Common Error Codes
- **400**: Bad Request - Invalid input parameters
- **401**: Unauthorized - Missing or invalid authorization
- **404**: Not Found - Endpoint doesn't exist
- **405**: Method Not Allowed - HTTP method not supported
- **500**: Internal Server Error - Server-side error

## Security Features

### CORS Configuration
All functions include proper CORS headers for cross-origin requests from your frontend application.

### Input Validation
Each function validates input parameters and returns appropriate error messages for invalid data.

### Environment-Based Configuration
Automatic switching between sandbox/production modes based on environment variables.

### Webhook Security
Stripe webhooks include signature verification to ensure requests are from Stripe.

### Database Security
Supabase proxy includes authorization checks and uses service role permissions safely.

## Monitoring & Logging

### Function Logs
Monitor function execution in the Netlify dashboard under Functions > [Function Name] > Logs.

### Error Tracking
All functions include comprehensive error logging with timestamps and request context.

### Health Monitoring
Use the `/health` endpoint on the Supabase proxy to monitor database connectivity.

## API Documentation

### Payment Processing Flow

1. **Create Payment Hold**: User requests ride, payment authorization created
2. **Driver Response Window**: 12-hour timeout for driver acceptance
3. **Payment Capture**: When driver accepts, authorization is captured
4. **Payment Refund**: If driver rejects or times out, authorization is voided/refunded

### WebHook Integration

Configure webhook endpoints in Stripe dashboard:
- **Endpoint URL**: `https://your-app.netlify.app/.netlify/functions/stripe-webhooks`
- **Events**: `payment_intent.succeeded`, `payment_intent.payment_failed`, `charge.dispute.created`

## Troubleshooting

### Common Issues

1. **Environment Variables Not Set**
   - Verify all required environment variables are configured in Netlify dashboard
   - Check spelling and ensure no extra spaces

2. **Payment Processing Failures**
   - Verify API keys are correct and not expired
   - Check if using test vs production keys appropriately
   - Ensure webhook endpoints are configured correctly

3. **Database Connection Issues**
   - Verify Supabase URL and service role key
   - Check RLS policies allow service role access
   - Use health check endpoint to test connectivity

4. **CORS Errors**
   - Verify function CORS headers match your domain
   - Check if requests include proper authentication headers

### Debug Mode

Enable detailed logging by setting environment variable:
```bash
DEBUG=true
```

This provides additional console output for troubleshooting function execution.

## Support

For deployment issues or function errors:
1. Check Netlify function logs
2. Verify environment variable configuration
3. Test endpoints with proper authentication
4. Review API documentation for correct request format