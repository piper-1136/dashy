<template>
<div class="market-pulse">
  <div class="pulse-row" v-for="row in rows" :key="row.key">
    <span class="label">{{ row.label }}</span>
    <div class="main">
      <span :class="['value', row.direction]">
        <span class="unit" v-if="row.unitPrefix">{{ row.unitPrefix }}</span>{{ row.value }}
        <span class="unit" v-if="row.unitSuffix">{{ row.unitSuffix }}</span>
      </span>
      <span :class="['sub', row.direction]">{{ row.sub }}</span>
    </div>
  </div>
</div>
</template>

<script>
import request from '@/utils/request';
import WidgetMixin from '@/mixins/WidgetMixin';
import { widgetApiEndpoints } from '@/utils/config/defaults';
import { putCommasInBigNum } from '@/utils/MiscHelpers';

const TROY_OUNCE_IN_GRAMS = 31.1034768;

export default {
  mixins: [WidgetMixin],
  data() {
    return {
      rates: null,
      gold: null,
      index: null,
      bitcoin: null,
    };
  },
  computed: {
    apiKey() {
      return this.parseAsEnvVar(this.options.apiKey);
    },
    secid() {
      return this.options.secid || '0.399006';
    },
    indexName() {
      const names = {
        '0.399006': '创业板指',
        '1.000001': '上证指数',
        '0.399001': '深证成指',
        '1.000300': '沪深300',
        '1.000688': '科创50',
      };
      return this.options.indexName || names[this.secid] || this.secid;
    },
    fxEndpoint() {
      return `${widgetApiEndpoints.exchangeRates}${this.apiKey}/latest/USD`;
    },
    /* Unified row list rendered in the widget */
    rows() {
      return [
        this.fxRow(),
        this.goldRow(),
        this.indexRow(),
        this.bitcoinRow(),
      ].filter(Boolean);
    },
  },
  methods: {
    fetchData() {
      const calls = [
        request.get(this.fxEndpoint),
        request.get(widgetApiEndpoints.goldPrice),
        request.get(`${widgetApiEndpoints.eastmoneyQuote}?secid=${this.secid}&fields=f43,f169,f170`),
        request.get(`${widgetApiEndpoints.bitcoinPrice}?symbol=BTCUSDT`),
      ];
      Promise.all(calls.map((p) => p.catch(() => null)))
        .then(([fx, gold, index, btc]) => {
          this.rates = this.parseFx(fx && fx.data);
          this.gold = this.parseGold(gold && gold.data);
          this.index = this.parseIndex(index && index.data);
          this.bitcoin = this.parseBitcoin(btc && btc.data);
        })
        .catch((error) => {
          this.error('Unable to fetch market data', error);
        })
        .finally(() => {
          this.finishLoading();
        });
    },
    parseFx(data) {
      const rates = data && data.conversion_rates;
      return rates && rates.CNY ? rates.CNY : null;
    },
    parseGold(data) {
      const usdPerOz = data && typeof data.price === 'number' ? data.price : NaN;
      if (!Number.isFinite(usdPerOz) || !this.rates) return null;
      return (usdPerOz * this.rates) / TROY_OUNCE_IN_GRAMS;
    },
    parseIndex(data) {
      const d = data && data.data;
      if (!d || typeof d.f43 !== 'number') return null;
      return {
        value: d.f43 / 100,
        change: (d.f170 || 0) / 100,
        changeAmount: (d.f169 || 0) / 100,
      };
    },
    parseBitcoin(data) {
      const usd = data && parseFloat(data.price);
      if (!Number.isFinite(usd)) return null;
      return usd;
    },
    fxRow() {
      if (!this.rates) return null;
      return {
        key: 'fx',
        label: '美元汇率',
        value: this.rates.toFixed(2),
        unitPrefix: '¥',
        unitSuffix: '/ $1',
        sub: '',
        direction: '',
      };
    },
    goldRow() {
      if (!this.gold) return null;
      return {
        key: 'gold',
        label: '黄金',
        value: this.gold.toFixed(2),
        unitPrefix: '¥',
        unitSuffix: '/ 克',
        sub: '',
        direction: '',
      };
    },
    indexRow() {
      if (!this.index) return null;
      const up = this.index.change >= 0;
      return {
        key: 'index',
        label: this.indexName,
        value: this.index.value.toFixed(2),
        unitPrefix: '',
        unitSuffix: '',
        sub: `${up ? '▲' : '▼'} ${up ? '+' : ''}${this.index.changeAmount} (${up ? '+' : ''}${this.index.change.toFixed(2)}%)`,
        direction: up ? 'up' : 'down',
      };
    },
    bitcoinRow() {
      if (!this.bitcoin || !this.rates) return null;
      const cny = this.bitcoin * this.rates;
      return {
        key: 'bitcoin',
        label: '比特币',
        value: putCommasInBigNum(Math.round(cny)),
        unitPrefix: '¥',
        unitSuffix: '',
        sub: `$ ${putCommasInBigNum(Math.round(this.bitcoin))}`,
        direction: '',
      };
    },
  },
};
</script>

<style scoped lang="scss">
.market-pulse {
  max-width: 360px;
  margin: 0 auto;
  color: var(--widget-text-color);
  .pulse-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0.35rem 0;
    &:not(:last-child) {
      border-bottom: 1px dashed var(--widget-text-color);
    }
    .label {
      opacity: var(--dimming-factor);
      font-size: 0.9rem;
      white-space: nowrap;
    }
    .main {
      display: flex;
      align-items: baseline;
      gap: 0.5rem;
      text-align: right;
      font-family: var(--font-monospace);
      .value {
        font-size: 1.15rem;
        font-weight: bold;
        .unit {
          font-size: 0.75rem;
          font-weight: normal;
          opacity: var(--dimming-factor);
          margin: 0 0.1rem;
        }
        &.up { color: var(--danger); }
        &.down { color: var(--success); }
      }
      .sub {
        font-size: 0.75rem;
        opacity: var(--dimming-factor);
        white-space: nowrap;
        &.up { color: var(--danger); opacity: 1; }
        &.down { color: var(--success); opacity: 1; }
      }
    }
  }
}
</style>
