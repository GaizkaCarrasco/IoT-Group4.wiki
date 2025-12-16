# Sistema de Papelera Inteligente - Documentación

Bienvenido a la documentación del Sistema de Papelera Inteligente con RFID y API de Reciclaje.

## Descripción General

Este proyecto implementa un sistema completo de papelera inteligente que permite:

- **Identificación de usuarios** mediante tarjetas RFID/NFC
- **Medición automática** del nivel de llenado con sensor ultrasónico
- **Registro de depósitos** en base de datos SQLite
- **Estadísticas en tiempo real** de uso por usuario
- **Integración con API pública** de puntos de reciclaje de Madrid
- **Panel web interactivo** para visualización de datos

## Componentes Principales

- [Hardware y Sensores](Hardware-y-Sensores)
- [Instalación y Configuración](Instalación-y-Configuración)
- [Estructura del Código](Estructura-del-Código)
- [API REST](API-REST)
- [Panel Web](Panel-Web)
- [Base de Datos](Base-de-Datos)

## Requisitos del Sistema

- Raspberry Pi con Grove Base Hat
- Python 3.7+
- Conexión a internet (para actualizar puntos de reciclaje)
- Navegador web moderno (para el panel web)

## Inicio Rápido

1. Instalar dependencias: `pip install -r requirements.txt`
2. Ejecutar sistema principal: `python PapeleraInteligente.py`
3. En otra terminal, iniciar API: `python papelera_api.py`
4. Abrir `papeleraWeb.html` en el navegador

Para más detalles, consulta la [guía de instalación completa](Instalación-y-Configuración).