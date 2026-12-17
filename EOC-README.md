## EOC File Updates

- packages/core/src/app/auto-loader.ts

```
// eoc custom interface
export interface ReturnsUpcharge {
  id: string;
  returnsUpchargeGroup: number[];
  returnsUpchargeRate: string;
}

// eoc custom interface
export interface EOCCheckoutConfig {
  isEnabled: boolean;
  showRecommendedMethod?: boolean;
  hideFreeShippingGroups?: number[];
  withdrawalTermsUrl?: string;
    enableReturns: boolean;
  returnsHideGroups: number[];
  returnsUpchargeRates?: ReturnsUpcharge[];
  returnsModalText?: string;
  returnsFormTitle?: string;
  returnsFieldLabel?: string;
  returnsEnableGhostProduct?: boolean;
  returnsFeeChangeText?: string;
}

export interface CustomCheckoutWindow extends Window {
  checkoutConfig: {
    ...
    manageShippingMethods?: EOCCheckoutConfig; // eoc custom field
  };
}
...

(async function autoLoad() {
...

// eslint-disable-next-line no-console
console.log('EOC Custom Checkout v4.0.0', window.checkoutConfig); // eoc custom log

...

})();
```

- packages/core/src/app/checkout/components/CartSummary.tsx

```
import LoopReturnsOption from '../../eoc/loop/LoopReturnsOption'; // eoc custom import

return (
    <LazyContainer loadingSkeleton={<CartSummarySkeleton />}>
    <aside aria-label="Cart Summary" className="layout-cart here">
        <CartSummaryComponent isMultiShippingMode={isMultiShippingMode} />
        <Extension region={ExtensionRegion.SummaryAfter} />
        {/* eoc custom component start */}
        <LoopReturnsOption />
        {/* eoc custom component end */}
    </aside>
    </LazyContainer>
);
```

- packages/core/src/app/order/OrderConfirmation/OrderConfirmation.tsx

```
import { setLoopOrderMetadata } from '../../eoc/loop/checkoutHelpers'; // eoc custom import

...
}, [permalinkStatus]);
...

  // EOC custom start
  useEffect(() => {
    const handleLoad = async () => {
      if (order) {
        await setLoopOrderMetadata(order);
      }
    };

    if (!isLoadingOrder) {
      handleLoad();
    }
  }, [order, isLoadingOrder]);
  // EOC custom end
```

- packages/core/src/app/payment/PaymentForm.tsx

```
import {
    ...
  isMobileView as isMobileViewUI,
} from '@bigcommerce/checkout/ui';

import WithdrawalTermsNotice from '../eoc/WithdrawalTermsNotice'; // eoc custom import
import LoopReturnsOption from '../eoc/loop/LoopReturnsOption'; // eoc custom import

  const isMobileView = isMobileViewUI(); // eoc custom const
return (
<Form className="checkout-form" testId="payment-form">
    {/* eoc custom component start */}
        {isMobileView && <LoopReturnsOption isPaymentStep={true} />}
    {/* eoc custom component end */}
    {usableStoreCredit > 0 ...}
    ...

    {invoicePaymentComment && <InvoicePaymentCommentField />}

    {/* eoc custom component start */}
        <WithdrawalTermsNotice />
    {/* eoc custom component end */}
    ...
</Form>
);
```

- packages/core/src/app/shipping/shippingOption/ShippingOptions.tsx

```
export interface WithCheckoutShippingOptionsProps {
    ...
    customer?: Customer; // eoc custom field
}

return {
    ...
    customer, // eoc custom prop
};
```

- packages/core/src/app/shipping/shippingOption/ShippingOptionsForm.tsx

```
import getFilteredShippingOptions from '../getFilteredShippingOptions'; // eoc custom import

const {
    ...
    customer, // eoc custom prop
} = props;

// Updated vars
const selectDefaultShippingOptions = async ({ data }: CheckoutSelectors) => {
    ...
    const { availableShippingOptions, id } = consignment;
    const filteredShippingOptions = getFilteredShippingOptions(availableShippingOptions, customer);
    // const recommendedOption = getRecommendedShippingOption(availableShippingOptions);
    const recommendedOption = getRecommendedShippingOption(filteredShippingOptions); // eoc custom update
    // const singleShippingOption = availableShippingOptions.length === 1 && availableShippingOptions[0];
    const singleShippingOption = filteredShippingOptions.length === 1 && filteredShippingOptions[0]; // eoc custom update
    const defaultShippingOption = recommendedOption || singleShippingOption;
    ...
};

return (
    <>
    ...
    <ShippingOptionsList
        consignmentId={consignment.id}
        inputName={`shippingOptionIds.${consignment.id}`}
        isLoading={isLoading(consignment.id)}
        isMultiShippingMode={isMultiShippingMode}
        onSelectedOption={selectShippingOption}
        selectedShippingOptionId={
            consignment.selectedShippingOption && consignment.selectedShippingOption.id
        }
        // shippingOptions={consignment.availableShippingOptions}
        shippingOptions={getFilteredShippingOptions(
            consignment?.availableShippingOptions,
            customer,
        )} // eoc custom update
    />
    </>
);
```

- packages/core/src/app/order/OrderSummaryItem.tsx

```
import { FEE_DISPLAY_NAME } from '../eoc/loop/types'; // eoc custom import

const isReturnsProduct = name === FEE_DISPLAY_NAME; // eoc custom const

return (
<div className="product" data-test="cart-item">

{/* eoc custom content start */}
  {isReturnsProduct && (
    <figure className="product-column product-figure">
      <img alt="Returns Arrow" src="https://k2sports.a.bigcontent.io/v1/static/returns-icon" />
    </figure>
  )}
  {!isReturnsProduct && <figure className="product-column product-figure">{image}</figure>}
{/* eoc custom content end */}

{/* eoc custom style for visibility */}
<figure className="product-column product-figure">{image}</figure>

...

<div
  className="product-column product-actions"
  style={{ visibility: isReturnsProduct ? 'hidden' : 'visible' }}
>
...
);
```

- packages/core/src/app/order/OrderSummaryDrawer.tsx

```
import LoopReturnsOption from '../eoc/loop/LoopReturnsOption'; // eoc custom import

...
<div className="cartDrawer-body">
  <h3 className="cartDrawer-items optimizedCheckout-headingPrimary">
    <TranslatedString
      data={{ count: getItemsCount(nonBundledLineItems) }}
      id="cart.item_count_text"
    />
  </h3>
  {/* eoc custom component start */}
  <LoopReturnsOption hideUI={true} />
  {/* eoc custom component end */}
  <a>
...
</div>
```

### Translations

Withdrawal Terms & Place Order button

- /Users/naitchison/git/bigcommerce-apps/bc-checkout-js/packages/locale/src/translations/de.json
- /Users/naitchison/git/bigcommerce-apps/bc-checkout-js/packages/locale/src/translations/en.json
- /Users/naitchison/git/bigcommerce-apps/bc-checkout-js/packages/locale/src/translations/es.json
- /Users/naitchison/git/bigcommerce-apps/bc-checkout-js/packages/locale/src/translations/fr.json
- /Users/naitchison/git/bigcommerce-apps/bc-checkout-js/packages/locale/src/translations/it.json

```
"optimized_checkout": {
    ...
    "withdrawal_terms": {
        (de) "notice_with_link_text": "Bitte beachten Sie und unsere <a href=\"{url}\" target=\"_blank\">Widerrufsbelehrung</a>."
        (en) "notice_with_link_text": "Please note our <a href=\"{url}\" target=\"_blank\">withdrawal policy</a>."
        (es) "notice_with_link_text": "Le rogamos que tome nota de nuestra <a href=\"{url}\" target=\"_blank\">política de anulación</a>."
        (fr) "notice_with_link_text": "Veuillez prendre connaissance de notre <a href=\"{url}\" target=\"_blank\">politique de rétractation</a>."
        (it) "notice_with_link_text": "La preghiamo di prendere visione della nostra <a href=\"{url}\" target=\"_blank\">politica di cancellazione</a>."
    }
},
```

## EOC New Files

- packages/core/src/app/eoc/WithdrawalTermsNotice.tsx
- packages/core/src/app/eoc/loop/LoopReturnsOption.scss
- packages/core/src/app/eoc/loop/LoopReturnsOption.tsx
- packages/core/src/app/eoc/loop/checkoutHelpers.ts
- packages/core/src/app/eoc/loop/types.ts
- packages/core/src/app/shipping/getFilteredShippingOptions.tsx
