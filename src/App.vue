<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';


const fileInput = ref(null);
const fileName = ref('');
const dataQuality = ref('');
const status = ref("")
const session = null;

const fileNotesInput = ref('The file is a standard Brazilian bank slip.');
const userQuestionInput = ref('Please extract and detail the boleto information, including beneficiary, payer, amount, due date, and barcode. Additionally, evaluate the quality of the extracted data and provide a brief analysis of the reliability of this information. within these items: "excellent", "good", "poor".');

const boletoData = ref({
  beneficiario: '',
  pagador: '',
  valor: '',
  vencimento: '',
  codigoBarras: ''
});

const qualityClass = computed(() => {
  return {
    'quality-excellent': dataQuality.value === 'excellent',
    'quality-good': dataQuality.value === 'good',
    'quality-poor': dataQuality.value === 'poor',
  };
});

const qualityText = computed(() => {
  switch (dataQuality.value) {
    case 'excellent': return 'Muito Bom!';
    case 'good': return 'Quase Bom!';
    case 'poor': return 'Ruim!';
    default: return 'Indefinido';
  }
});

const qualityDescription = computed(() => {
  switch (dataQuality.value) {
    case 'excellent': return 'Todos os dados foram extraídos com sucesso.';
    case 'good': return 'Alguns dados podem estar incompletos.';
    case 'poor': return 'Muitos dados não puderam ser identificados.';
    default: return 'Qualidade não avaliada.';
  }
});

const progressStyle = computed(() => {
  let width = 100;
  let backgroundColor = '#48bb78';

  if (dataQuality.value === 'good') {
    width = 70;
    backgroundColor = '#ecc94b';
  } else if (dataQuality.value === 'poor') {
    width = 30;
    backgroundColor = '#f56565';
  }

  return {
    width: `${width}%`,
    'background-color': backgroundColor
  };
});

function triggerFileInput() {
  fileInput.value?.click();
}

async function onFileChange(event) {
  const file = event.target.files[0];
  if (file && file.type === 'application/pdf') {
    fileName.value = file.name;
    await loadPDF(file);
    getResultPrompt();
  } else {
    alert('Por favor, selecione um arquivo PDF válido.');
    fileName.value = '';
  }
}

async function loadPDF(pdfFile) {
  await session.append([
    {
      role: 'user',
      content: [
        {
          type: 'text',
          value: `Here's one image. Notes: ${fileNotesInput.value}`,
        },
        { type: 'image', value: pdfFile },
      ],
    },
  ]);
}

async function getResultPrompt() {
  const data = await session.prompt(userQuestionInput.value);

  console.log(data);

  // boletoData.value = {
  //   beneficiary: data.beneficiary ?? '-',
  //   payer: data.payer ?? '---',
  //   amount: data.amount ?? '---',
  //   dueDate: data.dueDate ?? '---',
  //   barcode: data.barcode ?? '---',
  // };

  // dataQuality.value = data.qualities ?? '';
}

async function isAvailability() {
  const availability = await LanguageModel.availability();

  console.log(availability);

  if (availability == 'unavailable') {
    return 'O modelo Gemini Nano não está disponível neste dispositivo. Verifique os requisitos e tente novamente.'
  }

  if (availability == 'downloadable') {
    return 'Modelo Baixavel. Por favor, aguarde o download e a instalação do modelo Gemini Nano. Isso pode levar alguns minutos.'
  }

  if (availability == 'downloading') {
    return 'O modelo está sendo baixado. Por favor, aguarde a conclusão do download e da instalação do modelo Gemini Nano.'
  }

  if (availability != 'available') {
    return 'Algum erro ocorreu. Por favor, tente novamente mais tarde.'
  }
}

async function inicializarIA() {
  try {
    status.value = "Inicializando modelo..."

    status.value = await isAvailability();

    session = await LanguageModel.create({
      initialPrompts: [
        {
          role: 'system',
          content:
            'You are a skilled analyst who can extract data from PDF files in the invoice format and are also excellent at reporting on the quality of the data extracted from the document.',
        },
      ],
    });

    status.value = "Sessão criada com sucesso!"

  } catch (err) {
    status.value = "Erro ao inicializar IA: " + err.message
  }
}

</script>

<template>
  <header>
    <h1>Análise de Boletos
      <p class="subtitle">Faça upload do seu boleto e visualize as informações</p>
      <button v-if="!session" @click="inicializarIA" class="browse-btn">
        Ativar IA
      </button>
      <p v-if="status" class="mt-2">{{ status }}</p>
    </h1>

  </header>

  <main>
    <div class="main-content">
      <section class="upload-section">
        <div class="card">
          <div class="card-title">
            <i class="fas fa-file-upload"></i>
            Upload do Boleto
          </div>
          <div class="upload-area" @click="triggerFileInput">
            <div class="upload-icon">
              <i class="fas fa-file-pdf"></i>
            </div>
            <div class="upload-text">
              <h3>Arraste ou selecione o arquivo</h3>
              <p>Formatos suportados: PDF</p>
            </div>
            <div class="browse-btn">Procurar arquivos</div>
            <input type="file" class="hidden-input" ref="fileInput" @change="onFileChange" accept=".pdf">
            <div class="file-name" v-if="fileName">
              Arquivo selecionado: {{ fileName }}
            </div>
          </div>
        </div>
      </section>

      <section class="info-section">
        <div class="card">
          <div class="card-title">
            <i class="fas fa-info-circle"></i>
            Dados do Boleto
          </div>
          <div class="info-items">
            <div class="info-item">
              <span class="info-label">Beneficiário:</span>
              <span class="info-value">{{ boletoData.beneficiario || '---' }}</span>
            </div>
            <div class="info-item">
              <span class="info-label">Pagador:</span>
              <span class="info-value">{{ boletoData.pagador || '---' }}</span>
            </div>
            <div class="info-item">
              <span class="info-label">Valor:</span>
              <span class="info-value">{{ boletoData.valor || '---' }}</span>
            </div>
            <div class="info-item">
              <span class="info-label">Vencimento:</span>
              <span class="info-value">{{ boletoData.vencimento || '---' }}</span>
            </div>
            <div class="info-item">
              <span class="info-label">Código de Barras:</span>
              <span class="info-value">{{ boletoData.codigoBarras || '---' }}</span>
            </div>
          </div>

          <div class="quality-section">
            <div class="quality-title">Qualidade dos Dados</div>
            <div class="progress-bar">
              <div class="progress-fill" :style="progressStyle"></div>
            </div>
            <div class="quality-indicator" :class="qualityClass">
              {{ qualityText }}
            </div>
            <div class="quality-desc">
              {{ qualityDescription }}
            </div>
          </div>
        </div>
      </section>
    </div>
  </main>

</template>

<style scoped>
header {
  line-height: 1.5;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Poppins', sans-serif;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  color: #333;
  min-height: 100vh;
  padding: 20px;
}

.container {
  max-width: 1000px;
  margin: 0 auto;
}

header {
  text-align: center;
  margin-bottom: 40px;
}

h1 {
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 10px;
}

.subtitle {
  color: #7f8c8d;
  font-weight: 400;
}

.main-content {
  display: flex;
  flex-wrap: wrap;
  gap: 30px;
  justify-content: center;
}

.upload-section {
  flex: 1;
  min-width: 300px;
}

.info-section {
  flex: 1;
  min-width: 300px;
}

.card {
  background: white;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  padding: 25px;
  height: 100%;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.12);
}

.card-title {
  font-size: 18px;
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.upload-area {
  border: 2px dashed #a0aec0;
  border-radius: 12px;
  padding: 30px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
}

.upload-area:hover {
  border-color: #4299e1;
  background-color: #f8fafc;
}

.upload-icon {
  font-size: 48px;
  color: #4299e1;
  margin-bottom: 15px;
}

.upload-text {
  margin-bottom: 20px;
}

.upload-text h3 {
  font-weight: 500;
  color: #2d3748;
  margin-bottom: 5px;
}

.upload-text p {
  color: #718096;
  font-size: 14px;
}

.browse-btn {
  background-color: #4299e1;
  color: white;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: 500;
  display: inline-block;
  transition: background-color 0.3s ease;
}

.browse-btn:hover {
  background-color: #3182ce;
}

.hidden-input {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  opacity: 0;
  cursor: pointer;
}

.file-name {
  margin-top: 15px;
  font-size: 14px;
  color: #4a5568;
}

.info-item {
  display: flex;
  justify-content: space-between;
  padding: 12px 0;
  border-bottom: 1px solid #edf2f7;
}

.info-item:last-child {
  border-bottom: none;
}

.info-label {
  color: #718096;
  font-weight: 500;
}

.info-value {
  color: #2d3748;
  font-weight: 500;
  text-align: right;
  max-width: 60%;
}

.quality-section {
  margin-top: 30px;
  text-align: center;
}

.quality-title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 15px;
  color: #2c3e50;
}

.quality-indicator {
  display: inline-block;
  padding: 8px 20px;
  border-radius: 30px;
  font-weight: 500;
  margin-top: 10px;
  color: #000;
}

.quality-desc {
  margin-top: 10px;
  font-size: 14px;
  color: #000;
}

/* Cores para os estados de qualidade */
.quality-excellent {
  background-color: #c6f6d5;
  color: #276749;
}

.quality-good {
  background-color: #fefcbf;
  color: #744210;
}

.quality-poor {
  background-color: #fed7d7;
  color: #c53030;
}

.progress-bar {
  height: 10px;
  background-color: #e2e8f0;
  border-radius: 5px;
  overflow: hidden;
  margin-top: 15px;
}

.progress-fill {
  height: 100%;
  border-radius: 5px;
  transition: width 0.5s ease;
}

footer {
  text-align: center;
  margin-top: 50px;
  color: #718096;
  font-size: 14px;
}

@media (max-width: 768px) {
  .main-content {
    flex-direction: column;
  }
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }
}
</style>
