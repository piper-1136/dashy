<template>
<div class="bitcoin-price">
  <template v-if="price">
    <div class="price-row">
      <span class="label"><i class="fab fa-bitcoin"></i> Bitcoin</span>
      <span class="price">
        <span class="currency">¥</span>{{ price.cny }}
      </span>
    </div>
    <div class="secondary">
      <span class="usd">$ {{ price.usd }}</span>
      <span class="updated" v-if="lastUpdated">{{ lastUpdated }}</span>
    </div>
  </template>
</div>
</template>

<script>
import request from '@/utils/request';
import WidgetMixin from '@/mixins/WidgetMixin';
import { widgetApiEndpoints } from '@/utils/config/defaults';
import { putCommasInBigNum } from '@/utils/MiscHelpers';

export default {
  mixins: [WidgetMixin],
  data() {
    return {
      price: null,
      lastUpdated: null,
    };
  },
  computed: {
    btcEndpoint() {
      return `${widgetApiEndpoints.bitcoinPrice}?symbol=BTCUSDT`;
    },
    fxEndpoint() {
      return widgetApiEndpoints.fxRates;
    },
  },
  methods: {
    /* Fetch BTC/USDT price and USD->CNY rate in parallel */
    fetchData() {
      Promise.all([
        request.get(this.btcEndpoint),
        request.get(this.fxEndpoint),
      ])
        .then(([btcRes, fxRes]) => {
          this.processData(btcRes.data, fxRes.data);
        })
        .catch((error) => {
          this.error('Unable to fetch Bitcoin price', error);
        })
        .finally(() => {
          this.finishLoading();
        });
    },
    processData(btc, fx) {
      const usd = btc && parseFloat(btc.price);
      const usdToCny = fx && fx.rates && fx.rates.CNY;
      if (!Number.isFinite(usd) || !Number.isFinite(usdToCny)) {
        this.error('Unable to parse Bitcoin price or exchange rate');
        return;
      }
      this.price = {
        cny: putCommasInBigNum(Math.round(usd * usdToCny)),
        usd: putCommasInBigNum(Math.round(usd)),
      };
      this.lastUpdated = new Date().toLocaleTimeString();
    },
  },
};
</script>

<style scoped lang="scss">
.bitcoin-price {
  max-width: 320px;
  margin: 0 auto;
  color: var(--widget-text-color);
  .price-row {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    margin: 0.25rem 0;
    .label {
      opacity: var(--dimming-factor);
      font-size: 0.85rem;
      i { color: #f7931a; margin-right: 0.2rem; }
    }
    .price {
      font-family: var(--font-monospace);
      font-size: 1.4rem;
      font-weight: bold;
      .currency { font-size: 1rem; margin-right: 0.1rem; }
    }
  }
  .secondary {
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-family: var(--font-monospace);
    font-size: 0.85rem;
    opacity: var(--dimming-factor);
    .usd { color: var(--widget-text-color); }
    .updated { font-size: 0.65rem; }
  }
}
</style>
