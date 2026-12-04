<template>
<div class="stock-index">
  <template v-if="quote">
    <div class="index-row">
      <span class="name">{{ quote.name }}</span>
      <span :class="['value', quote.change >= 0 ? 'up' : 'down']">
        {{ quote.value }}
      </span>
    </div>
    <div class="change-row">
      <span :class="['change', quote.change >= 0 ? 'up' : 'down']">
        {{ quote.change >= 0 ? '▲' : '▼' }}
        {{ quote.change >= 0 ? '+' : '' }}{{ quote.changeAmount }}
        ({{ quote.change >= 0 ? '+' : '' }}{{ quote.change.toFixed(2) }}%)
      </span>
      <span class="updated" v-if="lastUpdated">{{ lastUpdated }}</span>
    </div>
  </template>
</div>
</template>

<script>
import request from '@/utils/request';
import WidgetMixin from '@/mixins/WidgetMixin';
import { widgetApiEndpoints } from '@/utils/config/defaults';

export default {
  mixins: [WidgetMixin],
  data() {
    return {
      quote: null,
      lastUpdated: null,
    };
  },
  computed: {
    /* The East Money secid to fetch, defaults to ChiNext (创业板指, 0.399006) */
    secid() {
      return this.options.secid || '0.399006';
    },
    /* Chinese index names (East Money names are GBK, so don't rely on the API field) */
    indexName() {
      const names = {
        '0.399006': '创业板指',
        '1.000001': '上证指数',
        '0.399001': '深证成指',
        '1.000300': '沪深300',
        '1.000688': '科创50',
      };
      return this.options.name || names[this.secid] || this.secid;
    },
    endpoint() {
      return `${widgetApiEndpoints.eastmoneyQuote}`
        + `?secid=${this.secid}&fields=f43,f169,f170`;
    },
  },
  methods: {
    fetchData() {
      request.get(this.endpoint)
        .then((response) => {
          this.processData(response.data);
        })
        .catch((error) => {
          this.error('Unable to fetch stock index', error);
        })
        .finally(() => {
          this.finishLoading();
        });
    },
    /* East Money returns values scaled by 100, e.g. f43=235409 means 2354.09 */
    processData(data) {
      const d = data && data.data;
      const value = d && typeof d.f43 === 'number' ? d.f43 / 100 : NaN;
      if (!Number.isFinite(value)) {
        this.error('Unable to find stock index value in response');
        return;
      }
      this.quote = {
        name: this.indexName,
        value: value.toFixed(2),
        change: (d.f170 || 0) / 100,
        changeAmount: ((d.f169 || 0) / 100).toFixed(2),
      };
      this.lastUpdated = new Date().toLocaleTimeString();
    },
  },
};
</script>

<style scoped lang="scss">
.stock-index {
  max-width: 320px;
  margin: 0 auto;
  color: var(--widget-text-color);
  .index-row {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    margin: 0.25rem 0;
    .name {
      opacity: var(--dimming-factor);
      font-size: 0.85rem;
    }
    .value {
      font-family: var(--font-monospace);
      font-size: 1.4rem;
      font-weight: bold;
      &.up { color: var(--danger); }
      &.down { color: var(--success); }
    }
  }
  .change-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-family: var(--font-monospace);
    font-size: 0.85rem;
    .change {
      &.up { color: var(--danger); }
      &.down { color: var(--success); }
    }
    .updated {
      opacity: var(--dimming-factor);
      font-size: 0.65rem;
    }
  }
}
</style>
