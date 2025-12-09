# Jarvis AI Assistant

A powerful Python-based AI assistant with voice and text communication capabilities, supporting multiple languages and featuring advanced AI conversation powered by Groq API.

## Features

- 🎤 **Voice Commands**: Listen to commands via microphone
- 🔊 **Voice Response**: Speak responses with accent support (Turkish, British English, Spanish)
- 📝 **Text Communication**: Modern GUI interface for text-based chat
- 🤖 **AI Chat**: Natural conversation with Groq API (Llama 3.1)
- 🔍 **Web Search**: Gather information from safe sources
- ⏰ **Time and Date**: Tell current time and date
- 🌐 **Wikipedia Search**: Search Wikipedia in multiple languages
- 💬 **Chat History**: Remembers context and provides intelligent responses
- 🎨 **Theme Support**: Multiple color themes with "change suit" command
- 🌍 **Multi-language**: Support for Turkish, English, and Spanish
- 🎙️ **Voice Chat Mode**: Dedicated voice-only conversation mode
- 💾 **Chat Management**: Save, load, create, and delete chat histories
- 🚫 **No Content Filters**: Fully uncensored AI responses

## Installation

1. Install required packages:
```bash
pip install -r requirements.txt
```

**IMPORTANT - PyAudio Installation (Windows):**

For Python 3.13, PyAudioWPatch is used (automatically installed from requirements.txt):
```bash
pip install pyaudiowpatch
```

**Optional - Groq AI API (For Better Conversations):**

For better AI conversations, you can add a Groq API key (free):
1. Get a free API key from https://console.groq.com/
2. Add it as an environment variable:
```bash
# Windows PowerShell
$env:GROQ_API_KEY="your-api-key-here"

# Windows CMD
set GROQ_API_KEY=your-api-key-here
```

The application works without an API key, but will provide simpler responses.

2. Run the program:
```bash
python jarvis.py
```

## Usage

### GUI Interface

When the program starts, a modern GUI window opens:

- **Text Area**: Type messages at the bottom and click "Send" or press Enter
- **Microphone Button**: Click "Turn On Microphone" to give voice commands
- **Voice Selection**: Male/Female voice options
- **Language Selection**: Choose between Turkish 🇹🇷, English 🇬🇧, and Spanish 🇪🇸
- **Voice Chat**: Click "Voice Chat" for a dedicated voice-only conversation mode
- **Chat History**: All conversations are saved and can be managed from the left panel
- **Theme Change**: Say "jarvis change suit" to cycle through color themes

### Example Questions

- **"What is Python?"** - Provides information about Python
- **"Tell me about Istanbul"** - Gathers information from the web about Istanbul
- **"How are you?"** - Natural conversation
- **"What time is it?"** - Tells current time
- **"Today's date"** - Tells today's date
- **"Hello"** - Greets and starts conversation

### Voice Commands

- **"Open [application]"** - Opens the specified application
- **"Start [application]"** - Starts the specified application
- **"Jarvis change suit"** - Changes the application color theme
- **"Voice chat"** - Opens dedicated voice chat mode

## Requirements

- Python 3.7+
- Microphone (for voice commands)
- Internet connection (for speech recognition and web search)
- Groq API key (optional, for better AI conversations)

## Advanced Features

### 🤖 Advanced AI Chat
- Real AI with natural conversation
- Remembers conversation history
- No repetition, provides varied responses
- Better understanding of questions
- **No content filters** - fully uncensored responses

### 🔍 Smart Web Search
- Gathers information from safe sites
- Automatically searches based on questions
- Summarizes and presents information

### 💬 Improved Question Understanding
- Understands more question types
- Maintains context
- Natural language processing

### 🎨 Theme System
- Multiple color themes
- Change themes with "jarvis change suit" command
- Modern dark theme by default

### 🌍 Multi-language Support
- Turkish with Turkish accent
- English with British accent
- Spanish with Spanish accent
- Automatic voice selection based on language

### 🎙️ Voice Chat Mode
- Dedicated full-screen voice chat window
- Voice-only conversation (no text display)
- Continuous listening mode
- Returns to main chat with button

## License

This project is licensed under the GNU General Public License v3.0 (GPL-3.0) with additional terms:

- **Freedom to Use**: Anyone is free to use, modify, and distribute this software
- **Modification Requirement**: If you modify this software, you **MUST** share your modifications publicly on GitHub (or similar public repository)
- **Distribution**: When distributing, you must include the LICENSE file and make source code available
- **Commercial Use**: Commercial use is permitted, but modifications must still be shared publicly on GitHub

See the [LICENSE](LICENSE) file for full details.

## Notes

- Microphone permission may be requested on first use
- Internet connection required for speech recognition (Google Speech Recognition)
- Turkish language support available
- Works without Groq API key (simple mode)
- All conversations are automatically saved
- Chats are automatically named based on conversation topic

---

# Jarvis AI Asistanı

Sesli ve yazılı iletişim özelliklerine sahip, çoklu dil desteği sunan ve Groq API ile güçlendirilmiş gelişmiş AI sohbet özelliklerine sahip güçlü bir Python tabanlı AI asistanı.

## Özellikler

- 🎤 **Sesli Komutlar**: Mikrofon üzerinden komutları dinler
- 🔊 **Sesli Yanıt**: Aksan desteği ile sesli yanıtlar (Türkçe, İngiliz İngilizcesi, İspanyolca)
- 📝 **Yazılı İletişim**: Yazılı sohbet için modern GUI arayüzü
- 🤖 **AI Sohbet**: Groq API (Llama 3.1) ile doğal konuşma
- 🔍 **Web Arama**: Güvenli kaynaklardan bilgi toplar
- ⏰ **Zaman ve Tarih**: Mevcut zamanı ve tarihi söyler
- 🌐 **Wikipedia Arama**: Çoklu dilde Wikipedia araması
- 💬 **Sohbet Geçmişi**: Bağlamı hatırlar ve akıllı yanıtlar verir
- 🎨 **Tema Desteği**: "change suit" komutu ile çoklu renk temaları
- 🌍 **Çoklu Dil**: Türkçe, İngilizce ve İspanyolca desteği
- 🎙️ **Sesli Sohbet Modu**: Özel sesli sohbet modu
- 💾 **Sohbet Yönetimi**: Sohbet geçmişlerini kaydet, yükle, oluştur ve sil
- 🚫 **İçerik Filtresi Yok**: Tamamen sansürsüz AI yanıtları

## Kurulum

1. Gerekli paketleri yükleyin:
```bash
pip install -r requirements.txt
```

**ÖNEMLİ - PyAudio Kurulumu (Windows):**

Python 3.13 için PyAudioWPatch kullanılıyor (requirements.txt'den otomatik yüklenecek):
```bash
pip install pyaudiowpatch
```

**Opsiyonel - Groq AI API (Daha İyi Sohbet İçin):**

Daha iyi AI sohbet için Groq API key ekleyebilirsiniz (ücretsiz):
1. https://console.groq.com/ adresinden ücretsiz API key alın
2. Environment variable olarak ekleyin:
```bash
# Windows PowerShell
$env:GROQ_API_KEY="your-api-key-here"

# Windows CMD
set GROQ_API_KEY=your-api-key-here
```

API key olmadan da çalışır, ancak daha basit yanıtlar verir.

2. Programı çalıştırın:
```bash
python jarvis.py
```

## Kullanım

### GUI Arayüzü

Program başladığında modern bir GUI penceresi açılır:

- **Yazma Alanı**: Alt kısımda mesaj yazıp "Gönder" butonuna tıklayın veya Enter'a basın
- **Mikrofon Butonu**: "Mikrofonu Aç" butonuna tıklayarak sesli komut verebilirsiniz
- **Ses Seçimi**: Erkek/Kadın ses seçenekleri
- **Dil Seçimi**: Türkçe 🇹🇷, İngilizce 🇬🇧 ve İspanyolca 🇪🇸 arasında seçim yapın
- **Sesli Sohbet**: Özel sesli sohbet modu için "Sesli Sohbet" butonuna tıklayın
- **Sohbet Geçmişi**: Tüm konuşmalar kaydedilir ve sol panelden yönetilebilir
- **Tema Değiştirme**: "jarvis change suit" diyerek renk temalarını değiştirin

### Örnek Sorular

- **"Python nedir?"** - Python hakkında bilgi verir
- **"İstanbul hakkında bilgi ver"** - İstanbul hakkında web'den bilgi toplar
- **"Nasılsın?"** - Doğal sohbet yapar
- **"Saat kaç?"** - Şu anki saati söyler
- **"Bugünün tarihi"** - Bugünün tarihini söyler
- **"Merhaba"** - Selamlaşır ve sohbet başlatır

### Sesli Komutlar

- **"[uygulama] aç"** - Belirtilen uygulamayı açar
- **"[uygulama] başlat"** - Belirtilen uygulamayı başlatır
- **"jarvis change suit"** - Uygulama renk temasını değiştirir
- **"sesli sohbet"** - Özel sesli sohbet modunu açar

## Gereksinimler

- Python 3.7+
- Mikrofon (sesli komut için)
- İnternet bağlantısı (ses tanıma ve web arama için)
- Groq API key (opsiyonel, daha iyi AI sohbet için)

## Gelişmiş Özellikler

### 🤖 Gelişmiş AI Sohbet
- Gerçek AI ile doğal konuşma
- Konuşma geçmişini hatırlar
- Tekrar etmez, çeşitli yanıtlar verir
- Soruları daha iyi anlar
- **İçerik filtresi yok** - tamamen sansürsüz yanıtlar

### 🔍 Akıllı Web Arama
- Güvenli sitelerden bilgi toplar
- Sorulara göre otomatik arama yapar
- Bilgileri özetler ve sunar

### 💬 İyileştirilmiş Soru Anlama
- Daha fazla soru tipini anlar
- Bağlamı korur
- Doğal dil işleme

### 🎨 Tema Sistemi
- Çoklu renk temaları
- "jarvis change suit" komutu ile tema değiştirme
- Varsayılan modern karanlık tema

### 🌍 Çoklu Dil Desteği
- Türkçe Türk aksanıyla
- İngilizce İngiliz aksanıyla
- İspanyolca İspanyol aksanıyla
- Dile göre otomatik ses seçimi

### 🎙️ Sesli Sohbet Modu
- Özel tam ekran sesli sohbet penceresi
- Sadece sesli konuşma (yazı gösterme yok)
- Sürekli dinleme modu
- Buton ile ana sohbete dönüş

## Lisans

Bu proje GNU General Public License v3.0 (GPL-3.0) altında lisanslanmıştır ve ek şartlar içerir:

- **Kullanım Özgürlüğü**: Herkes bu yazılımı kullanabilir, değiştirebilir ve dağıtabilir
- **Değişiklik Gereksinimi**: Bu yazılımı değiştirirseniz, değişikliklerinizi **MUTLAKA** GitHub'da (veya benzer bir kamu deposunda) paylaşmalısınız
- **Dağıtım**: Dağıtırken LICENSE dosyasını dahil etmeli ve kaynak kodunu erişilebilir yapmalısınız
- **Ticari Kullanım**: Ticari kullanıma izin verilir, ancak değişiklikler yine de GitHub'da kamuya açık olarak paylaşılmalıdır

Detaylar için [LICENSE](LICENSE) dosyasına bakın.

## Notlar

- İlk kullanımda mikrofon izni istenebilir
- Ses tanıma için internet bağlantısı gereklidir (Google Speech Recognition)
- Türkçe dil desteği mevcuttur
- Groq API key olmadan da çalışır (basit mod)
- Tüm konuşmalar otomatik olarak kaydedilir
- Sohbetler konuşma konusuna göre otomatik adlandırılır

---

# Asistente de IA Jarvis

Un asistente de IA potente basado en Python con capacidades de comunicación por voz y texto, que admite múltiples idiomas y cuenta con funciones avanzadas de chat de IA potenciadas por la API de Groq.

## Características

- 🎤 **Comandos de Voz**: Escucha comandos a través del micrófono
- 🔊 **Respuesta de Voz**: Habla respuestas con soporte de acento (Turco, Inglés Británico, Español)
- 📝 **Comunicación por Texto**: Interfaz GUI moderna para chat basado en texto
- 🤖 **Chat de IA**: Conversación natural con la API de Groq (Llama 3.1)
- 🔍 **Búsqueda Web**: Recopila información de fuentes seguras
- ⏰ **Hora y Fecha**: Dice la hora y fecha actual
- 🌐 **Búsqueda en Wikipedia**: Busca en Wikipedia en múltiples idiomas
- 💬 **Historial de Chat**: Recuerda el contexto y proporciona respuestas inteligentes
- 🎨 **Soporte de Temas**: Múltiples temas de color con comando "change suit"
- 🌍 **Multiidioma**: Soporte para Turco, Inglés y Español
- 🎙️ **Modo de Chat de Voz**: Modo de conversación solo por voz dedicado
- 💾 **Gestión de Chat**: Guarda, carga, crea y elimina historiales de chat
- 🚫 **Sin Filtros de Contenido**: Respuestas de IA completamente sin censura

## Instalación

1. Instala los paquetes requeridos:
```bash
pip install -r requirements.txt
```

**IMPORTANTE - Instalación de PyAudio (Windows):**

Para Python 3.13, se usa PyAudioWPatch (instalado automáticamente desde requirements.txt):
```bash
pip install pyaudiowpatch
```

**Opcional - API de Groq AI (Para Mejores Conversaciones):**

Para mejores conversaciones de IA, puedes agregar una clave de API de Groq (gratis):
1. Obtén una clave de API gratuita de https://console.groq.com/
2. Agrégala como variable de entorno:
```bash
# Windows PowerShell
$env:GROQ_API_KEY="your-api-key-here"

# Windows CMD
set GROQ_API_KEY=your-api-key-here
```

La aplicación funciona sin una clave de API, pero proporcionará respuestas más simples.

2. Ejecuta el programa:
```bash
python jarvis.py
```

## Uso

### Interfaz GUI

Cuando el programa se inicia, se abre una ventana GUI moderna:

- **Área de Texto**: Escribe mensajes en la parte inferior y haz clic en "Enviar" o presiona Enter
- **Botón de Micrófono**: Haz clic en "Activar Micrófono" para dar comandos de voz
- **Selección de Voz**: Opciones de voz Masculino/Femenino
- **Selección de Idioma**: Elige entre Turco 🇹🇷, Inglés 🇬🇧 y Español 🇪🇸
- **Chat de Voz**: Haz clic en "Chat de Voz" para un modo de conversación solo por voz dedicado
- **Historial de Chat**: Todas las conversaciones se guardan y se pueden gestionar desde el panel izquierdo
- **Cambio de Tema**: Di "jarvis change suit" para cambiar entre temas de color

### Ejemplos de Preguntas

- **"¿Qué es Python?"** - Proporciona información sobre Python
- **"Cuéntame sobre Estambul"** - Recopila información de la web sobre Estambul
- **"¿Cómo estás?"** - Conversación natural
- **"¿Qué hora es?"** - Dice la hora actual
- **"Fecha de hoy"** - Dice la fecha de hoy
- **"Hola"** - Saluda e inicia conversación

### Comandos de Voz

- **"Abrir [aplicación]"** - Abre la aplicación especificada
- **"Iniciar [aplicación]"** - Inicia la aplicación especificada
- **"Jarvis change suit"** - Cambia el tema de color de la aplicación
- **"Chat de voz"** - Abre el modo de chat de voz dedicado

## Requisitos

- Python 3.7+
- Micrófono (para comandos de voz)
- Conexión a Internet (para reconocimiento de voz y búsqueda web)
- Clave de API de Groq (opcional, para mejores conversaciones de IA)

## Características Avanzadas

### 🤖 Chat de IA Avanzado
- IA real con conversación natural
- Recuerda el historial de conversación
- Sin repetición, proporciona respuestas variadas
- Mejor comprensión de preguntas
- **Sin filtros de contenido** - respuestas completamente sin censura

### 🔍 Búsqueda Web Inteligente
- Recopila información de sitios seguros
- Busca automáticamente según preguntas
- Resume y presenta información

### 💬 Comprensión Mejorada de Preguntas
- Comprende más tipos de preguntas
- Mantiene el contexto
- Procesamiento de lenguaje natural

### 🎨 Sistema de Temas
- Múltiples temas de color
- Cambia temas con el comando "jarvis change suit"
- Tema oscuro moderno por defecto

### 🌍 Soporte Multiidioma
- Turco con acento turco
- Inglés con acento británico
- Español con acento español
- Selección automática de voz según el idioma

### 🎙️ Modo de Chat de Voz
- Ventana de chat de voz dedicada a pantalla completa
- Conversación solo por voz (sin mostrar texto)
- Modo de escucha continua
- Regresa al chat principal con botón

## Licencia

Este proyecto está licenciado bajo la GNU General Public License v3.0 (GPL-3.0) con términos adicionales:

- **Libertad de Uso**: Cualquiera puede usar, modificar y distribuir este software
- **Requisito de Modificación**: Si modificas este software, **DEBES** compartir tus modificaciones públicamente en GitHub (o repositorio público similar)
- **Distribución**: Al distribuir, debes incluir el archivo LICENSE y hacer disponible el código fuente
- **Uso Comercial**: Se permite el uso comercial, pero las modificaciones aún deben compartirse públicamente en GitHub

Consulta el archivo [LICENSE](LICENSE) para más detalles.

## Notas

- Se puede solicitar permiso del micrófono en el primer uso
- Se requiere conexión a Internet para reconocimiento de voz (Google Speech Recognition)
- Soporte de idioma turco disponible
- Funciona sin clave de API de Groq (modo simple)
- Todas las conversaciones se guardan automáticamente
- Los chats se nombran automáticamente según el tema de conversación

