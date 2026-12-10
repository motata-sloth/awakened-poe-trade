<template>
  <!-- tiered essence: one line for the checked essence -->
  <div v-if="rows && rows.length === 1"
    class="p-2 border-dashed border border-gray-600 rounded mt-2 flex text-gray-400 leading-none">
    <div class="flex-1"
      :title="t('trade_result.essence_swap_hint', [rows[0].outcomes, COST_AMOUNT, COST_ITEM])"
      >{{ t('trade_result.essence_swap') }} <i class="fas fa-arrow-right text-gray-600 px-1 text-xs"></i> {{ rows[0].ev }}
      <span class="text-gray-600">({{ t('trade_result.essence_swap_better', [rows[0].betterPct]) }})</span></div>
    <div :class="rows[0].reroll ? 'text-green-400' : 'text-gray-500'"
      >{{ rows[0].reroll ? t('trade_result.essence_reroll') : t('trade_result.essence_keep') }} {{ rows[0].diff }}</div>
  </div>
  <!-- swap group (special or Deafening color group): a verdict for each member -->
  <div v-else-if="rows"
    class="p-2 border-dashed border border-gray-600 rounded mt-2 text-gray-400 leading-none">
    <div class="mb-1.5" :title="t('trade_result.essence_swap_hint', [rows[0].outcomes, COST_AMOUNT, COST_ITEM])"
      >{{ t('trade_result.essence_swap') }}</div>
    <div v-for="row in rows" :key="row.name"
      class="flex py-0.5" :class="{ 'text-gray-200': row.name === item.info.refName }">
      <div class="flex-1">{{ row.label }} <span class="text-gray-600">{{ row.price }}</span></div>
      <div :class="row.reroll ? 'text-green-400' : 'text-gray-500'"
        >{{ row.reroll ? t('trade_result.essence_reroll') : t('trade_result.essence_keep') }} {{ row.diff }}</div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'
import { usePoeninja, displayRounding } from '@/web/background/Prices'
import { ParsedItem } from '@/parser'

const props = defineProps<{
  item: ParsedItem
}>()

// Harvest craft: exchange an essence for a random different essence of the same tier.
const ESSENCE_TIER = /^(Whispering|Muttering|Weeping|Wailing|Screaming|Shrieking|Deafening) Essence of /
// Essences that only swap within their group. Price-checking one shows a verdict for
// every member. The tierless essences swap among themselves ("Essence of Desolation" and
// "Essence of Trickery" also exist but are not part of it). Deafening essences swap
// within their icon color group.
const deafening = (...types: string[]) => types.map(type => `Deafening Essence of ${type}`)
const SWAP_GROUPS: string[][] = [
  ['Essence of Hysteria', 'Essence of Insanity', 'Essence of Horror', 'Essence of Delirium'],
  deafening('Anguish', 'Loathing', 'Spite', 'Zeal'), // red
  deafening('Doubt', 'Rage', 'Suffering', 'Wrath'), // yellow
  deafening('Anger', 'Fear', 'Sorrow', 'Torment'), // green
  deafening('Contempt', 'Greed', 'Hatred', 'Woe'), // blue
  deafening('Dread', 'Envy', 'Misery', 'Scorn') // purple
]
const COST_ITEM = 'Primal Crystallised Lifeforce'
const COST_AMOUNT = 30

const { t } = useI18n()
const { findPriceByQuery, findPricesByNamePrefix, autoCurrency } = usePoeninja()

function fmt (chaos: number) {
  const price = autoCurrency(Math.abs(chaos))
  return `${displayRounding(price.min)} ${price.currency}`
}

function findPrice (name: string) {
  return findPriceByQuery({ ns: 'ITEM', name, variant: undefined })
}

function findGroup (name: string) {
  return SWAP_GROUPS.find(group => group.includes(name))
}

// Prices of the essences a swap can turn `name` into, or null if it can't be swapped.
function swapOutcomes (name: string) {
  const group = findGroup(name)
  if (group) {
    return group
      .filter(other => other !== name)
      .map(findPrice)
      .filter(e => e != null)
  }
  const tier = ESSENCE_TIER.exec(name)
  if (!tier) return null
  return findPricesByNamePrefix('ITEM', tier[0])
    .filter(e => e.name !== name && !e.variant)
}

function evaluate (name: string, costPerSwap: number) {
  // assumes every outcome is equally likely
  const others = swapOutcomes(name)
  const current = findPrice(name)
  if (!others?.length || !current) return null

  const avg = others.reduce((sum, e) => sum + e.chaos, 0) / others.length
  const gain = avg - costPerSwap - current.chaos
  const better = others.filter(e => e.chaos - costPerSwap > current.chaos).length

  return {
    name,
    label: name.replace(/^.*Essence of /, ''),
    price: fmt(current.chaos),
    ev: fmt(avg - costPerSwap),
    reroll: gain > 0,
    diff: `${gain > 0 ? '+' : '−'}${fmt(gain)}`,
    betterPct: Math.round(better / others.length * 100),
    outcomes: others.length
  }
}

const rows = computed(() => {
  const name = props.item.info.refName
  if (props.item.info.namespace !== 'ITEM') return null

  const lifeforce = findPrice(COST_ITEM)
  if (!lifeforce) return null
  const cost = COST_AMOUNT * lifeforce.chaos

  const names = findGroup(name) ?? [name]
  // the checked essence must be priced, other group members are shown when available
  if (!evaluate(name, cost)) return null
  return names
    .map(n => evaluate(n, cost))
    .filter(row => row != null)
})
</script>
