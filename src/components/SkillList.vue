<script setup>
import { computed } from 'vue';
import { statusOptions } from '../data/options';
import { getAverageRating, getReputationScore, getStatusLabel } from '../utils/skillMetrics';

const props = defineProps({
  skills: {
    type: Array,
    required: true,
  },
  selectedId: {
    type: String,
    default: '',
  },
  filters: {
    type: Object,
    default: null,
  },
});

defineEmits(['select-skill']);

const emptyStateMessage = computed(() => {
  if (!props.filters) {
    return '当前筛选下没有技能，调整条件后再试。';
  }
  const { keyword, category, area } = props.filters;
  const conditions = [];
  if (keyword.trim()) {
    conditions.push(`关键词 "${keyword.trim()}"`);
  }
  if (category !== '全部') {
    conditions.push(`类别 "${category}"`);
  }
  if (area !== '全部') {
    conditions.push(`区域 "${area}"`);
  }
  if (conditions.length === 0) {
    return '当前还没有技能，快去发布第一个吧！';
  }
  return `当前筛选组合下没有匹配项：${conditions.join('、')}。可以尝试调整关键词、类别或区域条件。`;
});
</script>

<template>
  <section class="panel skill-list-panel">
    <div class="section-heading">
      <p class="eyebrow">浏览技能</p>
      <h2>交换列表</h2>
    </div>

    <div v-if="!skills.length" class="empty-state">{{ emptyStateMessage }}</div>

    <button
      v-for="skill in skills"
      :key="skill.id"
      class="skill-card"
      :class="{ active: skill.id === selectedId }"
      type="button"
      @click="$emit('select-skill', skill.id)"
    >
      <span class="card-topline">
        <span class="pill">{{ skill.category }}</span>
        <span class="status-chip" :class="skill.status">{{ getStatusLabel(skill.status, statusOptions) }}</span>
      </span>
      <strong>{{ skill.title }}</strong>
      <span class="muted">{{ skill.ownerName }} · {{ skill.area }}</span>
      <span class="card-meta">
        <span>信誉 {{ getReputationScore(skill) }}</span>
        <span>完成 {{ skill.completedCount }} 次</span>
        <span>评分 {{ getAverageRating(skill.reviews) || '暂无' }}</span>
      </span>
    </button>
  </section>
</template>
