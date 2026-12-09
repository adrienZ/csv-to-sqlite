<template>
  <UApp>
    <UContainer>

      <Head>
        <title>CSV to SQLite</title>
        <meta name="description" content="Turn your CSV file into a database" />
      </Head>


      <UCard class="mt-0">
        <div class="flex justify-between items-center">
          <div>
            <h1 class="text-primary font-bold text-2xl">CSV to SQLite</h1>
            <h2 class="italic">Turn your CSV file into a database</h2>
          </div>
          <ColorScheme>
            <USelect v-model="$colorMode.preference" :items="['system', 'light', 'dark']" class="w-28" />
          </ColorScheme>
        </div>
        <template #footer>
          <ul>
            <li>💻 &nbsp;100% local</li>
            <li>🚫 &nbsp;No data sent to server</li>
            <li>👤 &nbsp;Private and anonymous</li>
            <li>👁️ &nbsp;Open source</li>
            <li><a href="https://github.com/adrienZ/csv-to-sqlite"><UIcon name="i-uil-github" class="size-4 align-middle" />&nbsp; <span class="underline">Github</span></a></li>
          </ul>
        </template>
      </UCard>

      <div class="mt-20 flex justify-centers">
        <input v-if="!exportedUrl" type="file" accept=".csv"
          class="mx-auto px-6 py-4 rounded-md border-4 border-primary text-primary" @input="handleFileInput" />
        <UButton v-else icon="i-heroicons-arrow-down-tray" size="xl" :to="exportedUrl" class="mx-auto" color="primary"
          variant="solid" label="Download your SQLite database" download="export.sqlite" />
      </div>


      <div v-if="exportedUrl" class="flex mt-8">
        <UTextarea class="grow" v-model="directDbQuery" />
        <UButton @click="queryDb(directDbQuery)">Query database</UButton>
      </div>


      <div class="overflow-auto mt-10">
        <UTable v-model:sorting="sorting" :sorting-options="{ manualSorting: true }" :columns="tableColumns"
          :data="paginatedRows" :loading="isLoading" />
        <div v-if="tableData && tableData.length > currentPageSize"
          class="flex justify-end px-3 py-3.5 border-t border-default">
          <UPagination v-model:page="currentPage" :items-per-page="currentPageSize" :total="tableData?.length ?? 0" />
        </div>
      </div>

    </UContainer>
  </UApp>
</template>


<script setup lang="ts">
import initSqlite, { type Database } from "sql.js";
import sqlWasmUrl from 'sql.js/dist/sql-wasm.wasm?url'
import Papa from "papaparse"
import type { TableColumn } from "@nuxt/ui"
import type { SortingState } from "@tanstack/vue-table"

type Row = Record<string, string>
const UButton = resolveComponent("UButton")

const exportedUrl = ref<string>()
const tableData = ref<Row[]>()
const tableHeaders = ref<string[]>([])
const isLoading = ref(false);
const sorting = ref<SortingState>([])

const tableColumns = computed<TableColumn<Row>[]>(() => tableHeaders.value.map(key => ({
  accessorKey: key,
  header: ({ column }) => {
    const sorted = column.getIsSorted()
    return h(UButton, {
      color: "neutral",
      variant: "ghost",
      label: key,
      icon: sorted === "asc" ? "i-heroicons-bars-arrow-up" : sorted === "desc" ? "i-heroicons-bars-arrow-down" : "i-heroicons-arrows-up-down",
      class: "-mx-2.5",
      onClick: () => column.toggleSorting(sorted === "asc"),
    })
  },
})))

// Sort the whole result set (not just the current page), then paginate.
const sortedRows = computed(() => {
  const rows = tableData.value ?? []
  const [sort] = sorting.value
  if (!sort) return rows
  const direction = sort.desc ? -1 : 1
  return [...rows].sort((a, b) => direction * String(a[sort.id] ?? "").localeCompare(String(b[sort.id] ?? ""), undefined, { numeric: true }))
})

const paginatedRows = computed(() => {
  return sortedRows.value.slice((currentPage.value - 1) * currentPageSize.value, (currentPage.value) * currentPageSize.value)
})

const MY_TABLE_NAME = "imported"

function toSnakeCase(str: string): string {
  return str
    .replace(/[A-Z]/g, letter => `_${letter.toLowerCase()}`)
    .replace(/^_/, '')
    .replace(/[^a-z0-9_]/g, '');
}

function handleFileInput(event: Event): Promise<string> {
  const input = event.target as HTMLInputElement;
  if (!input.files || input.files.length === 0) {
    console.error('No files were selected.');
    throw new Error('No files were selected.');
  }

  const file = input.files[0];
  console.log(`Selected file: ${file.name}`);

  return new Promise((resolve, reject) => {
    isLoading.value = true;

    Papa.parse(file, {
      worker: true,
      complete(results) {
        resolve(results)
        handleRawCsv(results.data)
      },
    });

  }).finally(() => {
    isLoading.value = false;
  });
}

function sanitizeValue(value: string): string {
  return value.replace(/'/g, "''");
}


const INITIAL_QUERY = `SELECT * FROM ${MY_TABLE_NAME}`
const directDbQuery = ref(INITIAL_QUERY);
let db: Database;

async function handleRawCsv(rawCsvData: unknown[][]) {
  const [headers, ...rows] = rawCsvData;
  tableHeaders.value = headers.map(toSnakeCase)
  const SQL = await initSqlite({
    locateFile() {
      return sqlWasmUrl
    },
  });

  db = new SQL.Database();

  const columns = headers.map(header => `'${toSnakeCase(header)}' TEXT`).join(', ');
  const createTableSql = `CREATE TABLE IF NOT EXISTS ${MY_TABLE_NAME} (${columns})`;
  db.run(createTableSql)

  rows.forEach(row => {
    if (row.length < 2) {
      return;
    }

    const values = row.map(v => `'${sanitizeValue(v)}'`).join(", ")
    const placeholder = headers.map(h => `'${toSnakeCase(h)}'`).join(', ')
    const insertSql = `INSERT INTO ${MY_TABLE_NAME} (${placeholder}) VALUES (${values})`;

    db.run(insertSql)
  })

  const binaryArray = db.export();
  createDownloadLink(binaryArray);

  queryDb(directDbQuery.value);
}


function queryDb(query: string) {
  const result = db.exec(query).at(0);
  if (result) {
    const transformed = transformToSqlResult(result);
    tableData.value = transformed;
  }
}

function transformToSqlResult(data: { columns: string[], values: unknown[][] }): Row[] {
    return data.values.map(valueArray => {
        const customer: Row = {};
        data.columns.forEach((column, index) => {
            customer[column] = String(valueArray[index] ?? "");
        });
        return customer;
    });
}


function createDownloadLink(rawDatabase: Uint8Array) {
  const file = new Blob([rawDatabase], { type: "application/octet-stream" },);
  const url = URL.createObjectURL(file);
  exportedUrl.value = url;
}

const currentPage = ref(1);
const currentPageSize = ref(20);
watch([sorting, tableData], () => { currentPage.value = 1 })
</script>