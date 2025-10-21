<script lang="ts" setup>
import { useMutation, useQuery, useQueryClient } from '@tanstack/vue-query'
import ContractsCard from '@/components/Contracts/Card.vue'

import { useAgentStore } from '@/stores/agent'

const agentStore = useAgentStore()

// wird automatisch ausgefuehrt und get
const query = useQuery({
  queryFn: () => agentStore.agentApi.get('/my/contracts', {
    query: {
      page: 1,
      limit: 10,
    },
  }),
  queryKey: ['contracts'],
})

const queryClient = useQueryClient()

// nur wenn ge-called wird und post
const mutation = useMutation({
  mutationFn: (id: string) => {
    return agentStore.agentApi.post('/my/contracts/{contractId}/accept', {
      path: {
        contractId: id,
      },
    })
  },
  onSuccess: () => {
    return queryClient.invalidateQueries({ queryKey: ['contracts'] })
  },
})
</script>

<template>
  <div>
    <!-- For Schleife -->
    <ContractsCard
      v-for="contract in query.data.value?.data" :key="contract.id" :contract="contract"
      @accept="id => mutation.mutate(id)"
    />
    <!-- <pre>{{ query.data }}</pre> -->
  </div>
</template>
