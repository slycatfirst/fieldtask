<template>
    <div class=" pl-2 pr-2 pt-5 pb-3">
        <ListView :listData="timesheet" :header="timesheetHeader"></ListView>
    </div>
</template>
<script setup>
import { ref,inject } from 'vue';
import { createListResource } from 'frappe-ui';
import ListView from '../components/ListView.vue';
import { sessionResource } from '../data/session';

const employee = sessionResource.data.employee_id

const timesheetHeader = ref(['Date','Task','Activity Type','Hours'])

const timesheet = createListResource({
    doctype : "Timesheet",
    fields : ["start_date","time_logs.task","time_logs.activity_type","time_logs.hours","modified"],
    filters : {"employee" : employee},
    orderBy : "modified desc",
    transform(data){
    // копируем данные, убираем modified из верхнего уровня
        data = data.map(({ modified, ...rest }) => {
        // проходим по каждому time_log
        if (rest.time_logs && Array.isArray(rest.time_logs)) {
            rest.time_logs = rest.time_logs.map(log => {
            // преобразуем task → subject
            if (log.task) {
                const taskDoc = frappe.get_doc('Task', log.task); // или используйте кэш/async fetch если нужно
                log.task = taskDoc?.subject || log.task; // если subject есть, заменяем, иначе оставляем оригинал
            }
            // округление часов
            if (log.hours !== undefined) log.hours = Number(log.hours.toFixed(1));
            return log;
            });
        }
        return rest;
        });
        return data;
    },
    auto : true,
})
</script>