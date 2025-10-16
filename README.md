// Fichier : SIMNApp.java
// Auteur : [Ton nom]
// Projet : SIMN - Société Industrielle de Maintenance Navale
// Description : Application JavaFX de présentation de l'entreprise SIMN

import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.geometry.Pos;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.image.Image;
import javafx.scene.image.ImageView;
import javafx.scene.layout.*;
import javafx.scene.paint.Color;
import javafx.scene.text.Font;
import javafx.stage.Stage;

public class SIMNApp extends Application {

    @Override
    public void start(Stage stage) {
        stage.setTitle("SIMN - Société Industrielle de Maintenance Navale");

        // --- Logo ---
        ImageView logo = new ImageView(new Image("file:Logo SIMN pour projet lp.png"));
        logo.setFitHeight(100);
        logo.setPreserveRatio(true);

        Label title = new Label("S.I.M.N");
        title.setFont(Font.font("Arial", 36));
        title.setTextFill(Color.web("#004c91"));

        Label subtitle = new Label("La performance maritime, entretenue à quai.");
        subtitle.setFont(Font.font("Arial", 16));
        subtitle.setTextFill(Color.web("#0077b6"));

        VBox headerBox = new VBox(logo, title, subtitle);
        headerBox.setAlignment(Pos.CENTER);
        headerBox.setSpacing(10);
        headerBox.setPadding(new Insets(20, 0, 20, 0));
        headerBox.setBackground(new Background(new BackgroundFill(Color.web("#f0f8ff"), CornerRadii.EMPTY, Insets.EMPTY)));

        // --- Menu principal ---
        TabPane tabPane = new TabPane();
        tabPane.setTabClosingPolicy(TabPane.TabClosingPolicy.UNAVAILABLE);

        Tab accueilTab = new Tab("Accueil", createAccueilPane());
        Tab servicesTab = new Tab("Nos services", createServicesPane());
        Tab realisationsTab = new Tab("Nos réalisations", createRealisationsPane());
        Tab aproposTab = new Tab("À propos", createAProposPane());
        Tab contactTab = new Tab("Contact", createContactPane());

        tabPane.getTabs().addAll(accueilTab, servicesTab, realisationsTab, aproposTab, contactTab);

        VBox root = new VBox(headerBox, tabPane);
        Scene scene = new Scene(root, 1000, 700);

        // --- Style global ---
        scene.getStylesheets().add("https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap");
        root.setStyle("-fx-font-family: 'Roboto'; -fx-background-color: #ffffff;");

        stage.setScene(scene);
        stage.show();
    }

    // --- PAGE ACCUEIL ---
    private Pane createAccueilPane() {
        VBox vbox = new VBox();
        vbox.setPadding(new Insets(30));
        vbox.setSpacing(20);

        Label intro = new Label("Bienvenue chez la SIMN, spécialiste de la maintenance et de la réparation navale.");
        intro.setFont(Font.font("Arial", 18));
        intro.setWrapText(true);

        ImageView shipImage = new ImageView(new Image("https://upload.wikimedia.org/wikipedia/commons/thumb/8/8a/Dry_dock_-_ship_maintenance.jpg/800px-Dry_dock_-_ship_maintenance.jpg"));
        shipImage.setFitWidth(800);
        shipImage.setPreserveRatio(true);

        vbox.getChildren().addAll(intro, shipImage);
        vbox.setAlignment(Pos.TOP_CENTER);
        return vbox;
    }

    // --- PAGE SERVICES ---
    private Pane createServicesPane() {
        VBox vbox = new VBox();
        vbox.setPadding(new Insets(30));
        vbox.setSpacing(15);

        Label titre = new Label("Nos expertises au service de la performance navale");
        titre.setFont(Font.font("Arial", 22));
        titre.setTextFill(Color.web("#004c91"));

        String[] services = {
            "🛠️ Maintenance préventive et curative - Diagnostic, entretien et réparation des moteurs, pompes et systèmes hydrauliques.",
            "⚙️ Arrêts techniques complets - Gestion de projet, coordination des équipes, respect des délais d’immobilisation.",
            "⚡ Travaux mécaniques et électriques - Réparation, remplacement de composants, installation d’équipements.",
            "🎨 Carénage et peinture marine - Nettoyage haute pression, décapage, traitement anticorrosion et peinture.",
            "🔍 Expertise et contrôle - Inspections techniques, rapports de conformité, accompagnement réglementaire."
        };

        for (String s : services) {
            Label label = new Label(s);
            label.setWrapText(true);
            vbox.getChildren().add(label);
        }

        return vbox;
    }

    // --- PAGE RÉALISATIONS ---
    private Pane createRealisationsPane() {
        VBox vbox = new VBox();
        vbox.setPadding(new Insets(30));
        vbox.setSpacing(20);

        Label titre = new Label("Nos chantiers récents");
        titre.setFont(Font.font("Arial", 22));
        titre.setTextFill(Color.web("#004c91"));

        Label projet1 = new Label("🚢 Remorqueur “Aiglon” – Arrêt technique complet (2024)\nRénovation mécanique, remise en peinture, remplacement de la ligne d’arbre.");
        Label projet2 = new Label("⚓ Patrouilleur “Provence” – Maintenance structurelle (2025)\nTravaux sur coques et superstructures, contrôle des soudures.");

        vbox.getChildren().addAll(titre, projet1, projet2);
        return vbox;
    }

    // --- PAGE À PROPOS ---
    private Pane createAProposPane() {
        VBox vbox = new VBox();
        vbox.setPadding(new Insets(30));
        vbox.setSpacing(20);

        Label titre = new Label("Notre savoir-faire au service de la flotte");
        titre.setFont(Font.font("Arial", 22));
        titre.setTextFill(Color.web("#004c91"));

        Label texte = new Label("Créée par des techniciens passionnés, la SIMN s’appuie sur une solide expérience dans la maintenance et la réparation navale. Nous mettons la sécurité, la qualité et la rigueur au cœur de chacune de nos interventions.");
        texte.setWrapText(true);

        vbox.getChildren().addAll(titre, texte);
        return vbox;
    }

    // --- PAGE CONTACT ---
    private Pane createContactPane() {
        VBox vbox = new VBox();
        vbox.setPadding(new Insets(30));
        vbox.setSpacing(10);

        Label titre = new Label("Contactez la SIMN");
        titre.setFont(Font.font("Arial", 22));
        titre.setTextFill(Color.web("#004c91"));

        Label infos = new Label(
                "📍 Chantier Naval de Toulon\n" +
                "✉️ contact@simn.fr\n" +
                "☎️ 04 94 XX XX XX\n" +
                "🕓 Lundi – Vendredi : 8h00 à 17h00"
        );
        infos.setFont(Font.font("Arial", 16));

        vbox.getChildren().addAll(titre, infos);
        return vbox;
    }

    public static void main(String[] args) {
        launch();
    }
}
