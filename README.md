# literatura
API REST con Spring Boot
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

import com.google.gson.JsonObject;
import com.google.gson.JsonParser;

public class GeneradorElectronicoApp {

    private static final String ENDPOINT =
            "https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=";

    public static void main(String[] args) {
        try {
            String apiToken = obtenerApiKey();
            String promptJson = construirPrompt();

            String respuesta = enviarSolicitud(apiToken, promptJson);
            procesarRespuesta(respuesta);

        } catch (Exception e) {
            System.out.println("⚠️ Ocurrió un error inesperado:");
            e.printStackTrace();
        }
    }

    private static String obtenerApiKey() {
        String key = System.getenv("API_KEY");
        if (key == null || key.isEmpty()) {
            throw new RuntimeException("No se encontró la variable de entorno API_KEY");
        }
        return key;
    }

    private static String construirPrompt() {
        return """
            {
                "contents": [{
                    "parts": [{
                        "text": "Actúa como experto en tecnología y genera 3 nombres innovadores de dispositivos electrónicos. Solo devuelve los nombres, uno por línea."
                    }]
                }]
            }
            """;
    }

    private static String enviarSolicitud(String apiKey, String cuerpoJson)
            throws IOException, InterruptedException {

        HttpClient httpClient = HttpClient.newBuilder().build();

        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(ENDPOINT + apiKey))
                .header("Content-Type", "application/json")
                .POST(HttpRequest.BodyPublishers.ofString(cuerpoJson))
                .build();

        HttpResponse<String> response =
                httpClient.send(request, HttpResponse.BodyHandlers.ofString());

        if (response.statusCode() != 200) {
            throw new RuntimeException("Error HTTP: " + response.statusCode() +
                    "\nDetalle: " + response.body());
        }

        return response.body();
    }

    private static void procesarRespuesta(String cuerpoRespuesta) {

        JsonObject json = JsonParser.parseString(cuerpoRespuesta).getAsJsonObject();

        String resultado = json
                .getAsJsonArray("candidates")
                .get(0).getAsJsonObject()
                .getAsJsonObject("content")
                .getAsJsonArray("parts")
                .get(0).getAsJsonObject()
                .get("text").getAsString();

        System.out.println("🔌 PRODUCTOS GENERADOS:");
        System.out.println("------------------------");
        System.out.println(resultado);
    }
}
