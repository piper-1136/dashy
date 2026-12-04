<template>
<div class="gold-price">
  <template v-if="quote">
    <div class="price-row">
      <span class="label">{{ quote.name }}</span>
      <span class="price">
        <span class="currency">¥</span>{{ quote.price }}
        <span class="unit">/ 克</span>
      </span>
    </div>
    <div class="change-row">
      <span class="usd">$ {{ quote.usdPerOz }} / oz</span>
      <span class="updated" v-if="quote.time">{{ quote.time }}</span>
    </div>
  </template>
</div>
</template>

<script>
import request from '@/utils/request';
import WidgetMixin from '@/mixins/WidgetMixin';
import { widgetApiEndpoints } from '@/utils/config/defaults';

const TROY_OUNCE_IN_GRAMS = 31.1034768;

export default {
  mixins: [WidgetMixin],
  data() {
    return {
      quote: null,
    };
  },
  computed: {
    goldEndpoint() {
      return widgetApiEndpoints.goldPrice;
    },
    fxEndpoint() {
      return widgetApiEndpoints.fxRates;
    },
  },
  methods: {
    /* Fetch gold price (USD/oz) and USD->CNY rate in parallel, then convert to CNY/g */
    fetchData() {
      Promise.all([
        request.get(this.goldEndpoint),
        request.get(this.fxEndpoint),
      ])
        .then(([goldRes, fxRes]) => {
          this.processData(goldRes.data, fxRes.data);
        })
        .catch((error) => {
          this.error('Unable to fetch gold price', error);
        })
        .finally(() => {
          this.finishLoading();
        });
    },
    processData(gold, fx) {
      const usdPerOz = gold && typeof gold.price === 'number' ? gold.price : NaN;
      const usdToCny = fx && fx.rates && fx.rates.CNY;
      if (!Number.isFinite(usdPerOz) || !Number.isFinite(usdToCny)) {
        this.error('Unable to parse gold price or exchange rate');
        return;
      }
      const cnyPerGram = (usdPerOz * usdToCny) / TROY_OUNCE_IN_GRAMS;
      this.quote = {
        name: '黄金 Au99.99',
        price: cnyPerGram.toFixed(2),
        usdPerOz: usdPerOz.toFixed(2),
        time: gold.updatedAt
          ? new Date(gold.updatedAt).toLocaleString()
          : new Date().toLocaleString(),
      };
    },
  },
};
</script>

<style scoped lang="scss">
.gold-price {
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
    }
    .price {
      font-family: var(--font-monospace);
      font-size: 1.4rem;
      font-weight: bold;
      .currency { font-size: 1rem; margin-right: 0.1rem; }
      .unit { font-size: 0.75rem; opacity: var(--dimming-factor); margin-left: 0.15rem; }
    }
  }
  .change-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-family: var(--font-monospace);
    font-size: 0.85rem;
    opacity: var(--dimming-factor);
    .updated {
      font-size: 0.65rem;
    }
  }
}
</style>
