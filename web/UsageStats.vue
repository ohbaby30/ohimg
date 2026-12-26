<script setup lang="ts">
defineProps<{
 usage:{files:number;bytes:number;disk:{free:number;total:number}|null};
 formatBytes:(n:number)=>string
}>();
</script>

<template>
 <div class="stat-strip">
  <div>
   <span>全站图片</span>
   <strong>{{ usage.files }} <small>张</small>
   </strong>
  </div>
  <div>
   <span>图片占用空间</span>
   <strong>{{ formatBytes(usage.bytes) }}</strong>
  </div>
  <div>
   <span>服务器磁盘剩余</span>
   <strong v-if="usage.disk">{{ formatBytes(usage.disk.free) }} <small>/ {{ formatBytes(usage.disk.total) }}</small>
   </strong>
   <strong v-else>无法读取</strong>
  </div>
 </div>
</template>
