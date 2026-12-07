<div align="center">

<img src="https://github.com/gasparassi.png" width="140" style="border-radius:50%" alt="Eder Gasparassi" />

# Eder Gasparassi

**Desenvolvedor Back-end · PHP & Laravel · Arquitetura de Software**

<a href="https://github.com/gasparassi"><img src="https://img.shields.io/badge/GitHub-gasparassi-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
<a href="https://www.linkedin.com/in/elias-eder-gasparassi"><img src="https://img.shields.io/badge/LinkedIn-Eder%20Gasparassi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:gasparassi@gmail.com"><img src="https://img.shields.io/badge/E--mail-gasparassi%40gmail.com-B91C1C?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"></a>

</div>

---

## Perfil profissional

Desenvolvedor de software especializado em **back-end com PHP e Laravel**, com atuação em todo o ciclo de desenvolvimento: levantamento de requisitos, modelagem de dados, arquitetura, implementação, testes e implantação.

Meu trabalho é orientado por **código limpo, princípios SOLID e segurança**, com experiência na construção de **plataformas SaaS multi-tenant**, APIs RESTful, microsserviços, sistemas em tempo real e painéis administrativos. Complemento a atuação no back-end com conhecimentos em front-end moderno, conteinerização e automação de entregas.

---

## Competências técnicas

### Arquitetura e desenvolvimento back-end

- Projeto e desenvolvimento de **APIs RESTful** e **microsserviços** desacoplados
- **Arquitetura multi-tenant** com isolamento por `tenant_id`, cache e filas por cliente
- **Autenticação e autorização**: Laravel Sanctum, PASETO, policies e controle de acesso por perfil
- **Processamento assíncrono** com filas, jobs e monitoramento via Laravel Horizon
- **Comunicação em tempo real** com WebSockets utilizando Laravel Reverb
- **Integrações**: webhooks, gateways de pagamento e emissão de documentos fiscais (NFS-e Nacional)

### Qualidade de software

- Design Patterns, **Repository** e **Service Layer**, injeção de dependências
- Testes automatizados com **PHPUnit** e **Pest**
- Análise estática com **PHPStan** e padronização com **Laravel Pint** (PSR-12)
- Revisão de código com foco em segurança, performance e manutenibilidade

### Dados, infraestrutura e entrega

- Modelagem de bancos relacionais e otimização de consultas (MySQL, PostgreSQL, SQLite)
- Cache e sessões distribuídas com **Redis**
- Ambientes conteinerizados com **Docker**, **Docker Compose** e **Nginx**
- Integração e entrega contínuas com **GitHub Actions**

---

## Tecnologias

<div align="center">

<p><b>Linguagens</b></p>
<img src="https://skillicons.dev/icons?i=php,js,ts,python,dart,html,css&theme=light" alt="Linguagens" />

<p><b>Frameworks e bibliotecas</b></p>
<img src="https://skillicons.dev/icons?i=laravel,vue,angular,react,nodejs,flutter,bootstrap,tailwind,vite&theme=light" alt="Frameworks" />

<p>
<img src="https://img.shields.io/badge/Filament-FDAE4B?style=flat-square&logo=laravel&logoColor=white" alt="Filament" />
<img src="https://img.shields.io/badge/Livewire-FB70A9?style=flat-square&logo=livewire&logoColor=white" alt="Livewire" />
<img src="https://img.shields.io/badge/Blade-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Blade" />
<img src="https://img.shields.io/badge/Laravel%20Reverb-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel Reverb" />
<img src="https://img.shields.io/badge/Pinia-FFD859?style=flat-square&logo=vue.js&logoColor=black" alt="Pinia" />
<img src="https://img.shields.io/badge/Pest-F472B6?style=flat-square&logo=php&logoColor=white" alt="Pest" />
<img src="https://img.shields.io/badge/PHPUnit-3C9CD7?style=flat-square&logo=php&logoColor=white" alt="PHPUnit" />
<img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white" alt="Chart.js" />
<img src="https://img.shields.io/badge/PASETO-1f2937?style=flat-square&logoColor=white" alt="PASETO" />
</p>

<p><b>Bancos de dados e cache</b></p>
<img src="https://skillicons.dev/icons?i=mysql,postgres,sqlite,redis&theme=light" alt="Bancos de dados" />

<p><b>DevOps e ferramentas</b></p>
<img src="https://skillicons.dev/icons?i=docker,nginx,linux,git,github,githubactions,vscode&theme=light" alt="DevOps" />

<p>
<img src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose" />
<img src="https://img.shields.io/badge/Amazon%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white" alt="Amazon S3" />
<img src="https://img.shields.io/badge/Composer-885630?style=flat-square&logo=composer&logoColor=white" alt="Composer" />
<img src="https://img.shields.io/badge/PHPStan-1f2937?style=flat-square&logo=php&logoColor=white" alt="PHPStan" />
<img src="https://img.shields.io/badge/Laravel%20Pint-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel Pint" />
<img src="https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white" alt="GitHub Pages" />
</p>

</div>

---

## Projetos em destaque

### [Clinitran Exames v2](https://github.com/gasparassi/clinitran_v2) · [demo](https://gasparassi.github.io/clinitran_v2/)
Site institucional de clínica de trânsito com 6 páginas, simulador "Qual exame eu preciso?", filtro e busca de serviços e FAQ. Versão em Laravel com painel administrativo para o cliente editar cores, textos, slides, serviços e FAQ. Trabalho final do Módulo I da pós-graduação (IFSULDEMINAS).

`Laravel 13` `Filament 5` `Blade` `SQLite` `Bootstrap 5.3` `JavaScript`

### AuraLoc — Gestão de imóveis (SaaS multi-tenant)
Plataforma para gestão de imóveis por temporada e mensal, com tenant por subdomínio e isolamento por `tenant_id` com chaves estrangeiras compostas. Proprietários, receitas e despesas com rateio por período, reformas, prestadores, inventário e documentos. Dashboard financeiro, alertas de vencimento (IPTU, condomínio, garantias) e relatórios de faturamento × meta e ROI em PDF e Excel.

`Laravel 12` `PHP 8.4` `MySQL 8.4` `Redis` `S3` `Blade` `Bootstrap 5` `Chart.js` `Vite` `Docker` `PHPUnit` `PHPStan` `GitHub Actions`

### [Clinitran Exames](https://github.com/gasparassi/clinitran) · [demo](https://gasparassi.github.io/clinitran/)
Primeira versão do site, com formulário de contato persistido e área administrativa; deploy estático automatizado no GitHub Pages.

`PHP 8.2` `PDO/SQLite` `Composer (PSR-4)` `phpdotenv` `Bootstrap 5.3` `JavaScript` `Pint` `GitHub Actions`

### [ToDo App](https://github.com/gasparassi/todo-app)
Ambiente cliente/servidor orquestrado com Docker Compose: proxy reverso Nginx, API REST em PHP-FPM e banco MySQL.

`Docker Compose` `Nginx` `PHP 8.5 (FPM, PDO)` `MySQL 8` `JavaScript` `Bootstrap`

### Real-time Chat
Aplicação de mensagens instantâneas baseada em WebSockets, com broadcasting de eventos e atualização em tempo real da interface.

`Laravel Reverb` `Laravel Echo` `Vue.js`

### Autenticação com PASETO
API com autenticação stateless baseada em tokens PASETO, uma alternativa ao JWT com garantias criptográficas mais rígidas.

`Laravel` `PASETO` `REST`

### Admin Panel SPA Boilerplate
Estrutura base para painéis administrativos em arquitetura SPA, com gerenciamento de estado centralizado e autenticação integrada.

`Laravel` `Vue 3` `Pinia` `Vite`

### Microsserviço de Endereços
Serviço independente e conteinerizado para consulta e gestão de endereços, projetado para ser consumido por outras aplicações.

`Laravel` `Docker` `Nginx` `MySQL`

### Vehicles Tracking
Sistema de rastreamento e gestão de veículos.

`Laravel` `MySQL`

### Painéis administrativos com Filament
Painéis de gestão completos com CRUDs, filtros, relatórios e controle de permissões.

`Laravel` `Filament` `Livewire` `Tailwind CSS`

---

<!--
## Experiência profissional

**Cargo** — Empresa
_mês/ano – atual_
- Principal realização ou responsabilidade
- Principal realização ou responsabilidade

## Formação acadêmica

**Curso** — Instituição
_ano – ano_
-->

## Indicadores no GitHub

<div align="center">

<img width="100%" src="https://raw.githubusercontent.com/gasparassi/gasparassi/main/profile-summary-card-output/github/0-profile-details.svg" alt="Contribuições no GitHub" />
<img width="49%" src="https://raw.githubusercontent.com/gasparassi/gasparassi/main/profile-summary-card-output/github/3-stats.svg" alt="Estatísticas do GitHub" />
<img width="49%" src="https://raw.githubusercontent.com/gasparassi/gasparassi/main/profile-summary-card-output/github/2-most-commit-language.svg" alt="Linguagens mais usadas" />

</div>

---

## Contato

Estou disponível para oportunidades profissionais, consultorias e projetos colaborativos.

- **E-mail:** [gasparassi@gmail.com](mailto:gasparassi@gmail.com)
- **LinkedIn:** [Linkedin](https://www.linkedin.com/in/elias-eder-gasparassi)
- **GitHub:** [github.com/gasparassi](https://github.com/gasparassi)
