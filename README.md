# Muenchen-RP-VC
Public
MUENCHEN-RP-VC/
│
├── src/
│   ├── index.js
│   ├── commands.js
│   └── storage.js
│
├── public/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── data/
│   └── applications.json
│
├── .env
├── .gitignore
└── package.json
{
  "name": "muenchen-rp-vc",
  "version": "1.0.0",
  "description": "München RP VC Discord Management System",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "dev": "node --watch src/index.js"
  },
  "dependencies": {
    "discord.js": "^14.25.1",
    "dotenv": "^16.4.7",
    "express": "^5.1.0"
  }
}

require("dotenv").config();

const express = require("express");
const path = require("node:path");

const {
    Client,
    GatewayIntentBits,
    Events,
    REST,
    Routes,
    SlashCommandBuilder,
    EmbedBuilder,
    ActionRowBuilder,
    ButtonBuilder,
    ButtonStyle,
    ModalBuilder,
    TextInputBuilder,
    TextInputStyle,
    PermissionFlagsBits
} = require("discord.js");

const {
    loadApplications,
    saveApplications
} = require("./storage");

// ==============================
// CONFIGURATION
// ==============================

const required = [
    "DISCORD_TOKEN",
    "CLIENT_ID",
    "GUILD_ID",
    "APPLICATION_CHANNEL_ID"
];

for (const key of required) {
    if (!process.env[key]) {
        throw new Error("Missing environment variable: " + key);
    }
}

const ROLES = {
    polizei: process.env.POLIZEI_ROLE_ID,
    feuerwehr: process.env.FEUERWEHR_ROLE_ID,
    rettung: process.env.RETTUNG_ROLE_ID
};

const DEPARTMENTS = {
    polizei: "Polizei",
    feuerwehr: "Feuerwehr",
    rettung: "Rettungsdienst"
};

// ==============================
// DISCORD CLIENT
// ==============================

const client = new Client({
    intents: [
        GatewayIntentBits.Guilds,
        GatewayIntentBits.GuildMembers
    ]
});

// ==============================
// SLASH COMMANDS
// ==============================

const departmentChoices = [
    { name: "Polizei", value: "polizei" },
    { name: "Feuerwehr", value: "feuerwehr" },
    { name: "Rettungsdienst", value: "rettung" }
];

const commands = [
    new SlashCommandBuilder()
        .setName("bewerben")
        .setDescription("Starte deine Abteilungsbewerbung.")
        .addStringOption(option =>
            option.setName("abteilung")
                .setDescription("Deine gewünschte Abteilung")
                .setRequired(true)
                .addChoices(...departmentChoices)
        ),

    new SlashCommandBuilder()
        .setName("status")
        .setDescription("Zeigt den Bot-Status."),

    new SlashCommandBuilder()
        .setName("team")
        .setDescription("Verwaltet die Abteilungsteamrollen.")
        .setDefaultMemberPermissions(
            PermissionFlagsBits.ManageRoles
        )
        .addSubcommand(sub =>
            sub.setName("hinzufuegen")
                .setDescription("Mitglied einer Abteilung hinzufügen.")
                .addUserOption(option =>
                    option.setName("mitglied")
                        .setDescription("Mitglied auswählen")
                        .setRequired(true)
                )
                .addStringOption(option =>
                    option.setName("abteilung")
                        .setDescription("Abteilung auswählen")
                        .setRequired(true)
                        .addChoices(...departmentChoices)
                )
        )
        .addSubcommand(sub =>
            sub.setName("entfernen")
                .setDescription("Mitglied aus einer Abteilung entfernen.")
                .addUserOption(option =>
                    option.setName("mitglied")
                        .setDescription("Mitglied auswählen")
                        .setRequired(true)
                )
                .addStringOption(option =>
                    option.setName("abteilung")
                        .setDescription("Abteilung auswählen")
                        .setRequired(true)
                        .addChoices(...departmentChoices)
                )
        )
].map(command => command.toJSON());

// ==============================
// COMMAND REGISTRATION
// ==============================

async function registerCommands() {
    const rest = new REST({ version: "10" })
        .setToken(process.env.DISCORD_TOKEN);

    await rest.put(
        Routes.applicationGuildCommands(
            process.env.CLIENT_ID,
            process.env.GUILD_ID
        ),
        { body: commands }
    );

    console.log("Slash commands registered.");
}

// ==============================
// APPLICATION EMBED
// ==============================

function applicationEmbed(data) {
    return new EmbedBuilder()
        .setColor(
            data.status === "Angenommen"
                ? 0x22AA66
                : data.status === "Abgelehnt"
                    ? 0xCC2222
                    : 0xAA1428
        )
        .setTitle("MÜNCHEN RP VC | BEWERBUNG")
        .addFields(
            {
                name: "Bewerber",
                value: `<@${data.userId}>`,
                inline: true
            },
            {
                name: "Abteilung",
                value: DEPARTMENTS[data.department],
                inline: true
            },
            {
                name: "Alter",
                value: data.age,
                inline: true
            },
            {
                name: "Erfahrung",
                value: data.experience
            },
            {
                name: "Status",
                value: data.status
            }
        )
        .setFooter({
            text: "München RP VC | Bewerbungssystem"
        })
        .setTimestamp();
}

// ==============================
// INTERACTION HANDLER
// ==============================

client.on(Events.InteractionCreate, async interaction => {
    try {

        // SLASH COMMANDS

        if (interaction.isChatInputCommand()) {

            if (interaction.commandName === "status") {
                const embed = new EmbedBuilder()
                    .setColor(0xAA1428)
                    .setTitle("MÜNCHEN RP VC | SYSTEM STATUS")
                    .addFields(
                        {
                            name: "Bot",
                            value: "Online",
                            inline: true
                        },
                        {
                            name: "Server",
                            value: String(client.guilds.cache.size),
                            inline: true
                        }
                    );

                return interaction.reply({
                    embeds: [embed],
                    ephemeral: true
                });
            }

            if (interaction.commandName === "bewerben") {
                const department =
                    interaction.options.getString("abteilung");

                const modal = new ModalBuilder()
                    .setCustomId("apply:" + department)
                    .setTitle("München RP VC Bewerbung");

                const name = new TextInputBuilder()
                    .setCustomId("name")
                    .setLabel("Dein Name")
                    .setStyle(TextInputStyle.Short)
                    .setRequired(true)
                    .setMaxLength(60);

                const age = new TextInputBuilder()
                    .setCustomId("age")
                    .setLabel("Dein Alter")
                    .setStyle(TextInputStyle.Short)
                    .setRequired(true)
                    .setMaxLength(3);

                const experience = new TextInputBuilder()
                    .setCustomId("experience")
                    .setLabel("Deine RP-Erfahrung")
                    .setStyle(TextInputStyle.Paragraph)
                    .setRequired(true)
                    .setMaxLength(1000);

                modal.addComponents(
                    new ActionRowBuilder().addComponents(name),
                    new ActionRowBuilder().addComponents(age),
                    new ActionRowBuilder().addComponents(experience)
                );

                return interaction.showModal(modal);
            }

            if (interaction.commandName === "team") {
                if (!interaction.memberPermissions?.has(
                    PermissionFlagsBits.ManageRoles
                )) {
                    return interaction.reply({
                        content: "Keine Berechtigung.",
                        ephemeral: true
                    });
                }

                const subcommand =
                    interaction.options.getSubcommand();

                const user =
                    interaction.options.getUser("mitglied");

                const department =
                    interaction.options.getString("abteilung");

                const roleId = ROLES[department];

                if (!roleId) {
                    return interaction.reply({
                        content: "Rollen-ID fehlt in der Konfiguration.",
                        ephemeral: true
                    });
                }

                const member =
                    await interaction.guild.members.fetch(user.id);

                const role =
                    await interaction.guild.roles.fetch(roleId);

                if (!role) {
                    return interaction.reply({
                        content: "Die Discord-Rolle wurde nicht gefunden.",
                        ephemeral: true
                    });
                }

                if (subcommand === "hinzufuegen") {
                    await member.roles.add(role);
                } else {
                    await member.roles.remove(role);
                }

                return interaction.reply({
                    content:
                        `${user} wurde ${
                            subcommand === "hinzufuegen"
                                ? "hinzugefügt zu"
                                : "entfernt aus"
                        } **${DEPARTMENTS[department]}**.`,
                    ephemeral: true
                });
            }
        }

        // APPLICATION MODAL SUBMISSION

        if (
            interaction.isModalSubmit() &&
            interaction.customId.startsWith("apply:")
        ) {
            const department =
                interaction.customId.split(":")[1];

            const channel =
                await client.channels.fetch(
                    process.env.APPLICATION_CHANNEL_ID
                );

            if (!channel || !channel.isTextBased()) {
                return interaction.reply({
                    content: "Bewerbungskanal nicht gefunden.",
                    ephemeral: true
                });
            }

            const applications = loadApplications();

            const id = Date.now().toString(36);

            const data = {
                id,
                userId: interaction.user.id,
                department,
                name: interaction.fields.getTextInputValue("name"),
                age: interaction.fields.getTextInputValue("age"),
                experience:
                    interaction.fields.getTextInputValue("experience"),
                status: "Ausstehend"
            };

            applications[id] = data;
            saveApplications(applications);

            const buttons = new ActionRowBuilder()
                .addComponents(
                    new ButtonBuilder()
                        .setCustomId("app:approve:" + id)
                        .setLabel("Annehmen")
                        .setStyle(ButtonStyle.Success),

                    new ButtonBuilder()
                        .setCustomId("app:reject:" + id)
                        .setLabel("Ablehnen")
                        .setStyle(ButtonStyle.Danger)
                );

            await channel.send({
                embeds: [applicationEmbed(data)],
                components: [buttons]
            });

            return interaction.reply({
                content:
                    "Deine Bewerbung wurde erfolgreich eingereicht!",
                ephemeral: true
            });
        }

        // APPLICATION APPROVAL / REJECTION

        if (
            interaction.isButton() &&
            interaction.customId.startsWith("app:")
        ) {
            if (!interaction.memberPermissions?.has(
                PermissionFlagsBits.ManageGuild
            )) {
                return interaction.reply({
                    content: "Du darfst keine Bewerbungen bearbeiten.",
                    ephemeral: true
                });
            }

            const [, action, id] =
                interaction.customId.split(":");

            const applications = loadApplications();
            const data = applications[id];

            if (!data) {
                return interaction.reply({
                    content: "Bewerbung nicht gefunden.",
                    ephemeral: true
                });
            }

            if (data.status !== "Ausstehend") {
                return interaction.reply({
                    content: "Diese Bewerbung wurde bereits bearbeitet.",
                    ephemeral: true
                });
            }

            if (action === "approve") {
                const roleId = ROLES[data.department];

                if (!roleId) {
                    return interaction.reply({
                        content: "Die Abteilungsrolle ist nicht konfiguriert.",
                        ephemeral: true
                    });
                }

                const member =
                    await interaction.guild.members.fetch(data.userId);

                await member.roles.add(roleId);

                data.status = "Angenommen";
            } else if (action === "reject") {
                data.status = "Abgelehnt";
            } else {
                return interaction.reply({
                    content: "Unbekannte Aktion.",
                    ephemeral: true
                });
            }

            data.processedBy = interaction.user.id;
            data.processedAt = new Date().toISOString();

            saveApplications(applications);

            await interaction.update({
                embeds: [applicationEmbed(data)],
                components: []
            });

            const applicant =
                await client.users.fetch(data.userId);

            await applicant.send(
                `Deine Bewerbung bei München RP VC wurde **${data.status}**.`
            ).catch(() => {});

            return;
        }

    } catch (error) {
        console.error(error);

        if (!interaction.replied && !interaction.deferred) {
            await interaction.reply({
                content: "Ein interner Fehler ist aufgetreten.",
                ephemeral: true
            }).catch(() => {});
        }
    }
});

// ==============================
// WEBSITE SERVER
// ==============================

const app = express();

app.use(express.json({ limit: "10kb" }));

app.use(express.static(
    path.join(__dirname, "../public")
));

app.get("/api/status", (req, res) => {
    const applications = loadApplications();

    res.json({
        online: client.isReady(),
        guilds: client.guilds.cache.size,
        applications: Object.keys(applications).length,
        pending: Object.values(applications)
            .filter(a => a.status === "Ausstehend").length
    });
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Website running on port ${PORT}`);
});

// ==============================
// START SYSTEM
// ==============================

client.once(Events.ClientReady, async () => {
    console.log(`Logged in as ${client.user.tag}`);

    try {
        await registerCommands();
    } catch (error) {
        console.error("Command registration failed:", error);
    }
});

client.login(process.env.DISCORD_TOKEN);

const fs = require("node:fs");
const path = require("node:path");

const DATA_DIR = path.join(__dirname, "../data");
const FILE = path.join(DATA_DIR, "applications.json");

function loadApplications() {
    if (!fs.existsSync(FILE)) {
        fs.mkdirSync(DATA_DIR, { recursive: true });
        fs.writeFileSync(FILE, "{}");
    }

    return JSON.parse(fs.readFileSync(FILE, "utf8"));
}

function saveApplications(data) {
    fs.mkdirSync(DATA_DIR, { recursive: true });

    const temp = FILE + ".tmp";
    fs.writeFileSync(temp, JSON.stringify(data, null, 2));
    fs.renameSync(temp, FILE);
}

module.exports = {
    loadApplications,
    saveApplications
};

DISCORD_TOKEN=DEIN_BOT_TOKEN
CLIENT_ID=DEINE_BOT_ID
GUILD_ID=DEINE_SERVER_ID

APPLICATION_CHANNEL_ID=BEWERBUNGS_KANAL_ID

POLIZEI_ROLE_ID=POLIZEI_ROLLEN_ID
FEUERWEHR_ROLE_ID=FEUERWEHR_ROLLEN_ID
RETTUNG_ROLE_ID=RETTUNGSDIENST_ROLLEN_ID

PORT=3000

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #070707;
    color: #ffffff;
    font-family: Arial, sans-serif;
    min-height: 100vh;
}

.topbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 7%;
    background: #10090b;
    border-bottom: 1px solid #641522;
}

.brand {
    display: flex;
    align-items: center;
    gap: 14px;
}

.logo {
    background: #a90020;
    color: white;
    padding: 12px 17px;
    border-radius: 10px;
    font-size: 24px;
    font-weight: bold;
}

.brand h2 {
    color: #ff354c;
    font-size: 18px;
}

.brand small {
    color: #9c8589;
    letter-spacing: 2px;
}

.online {
    color: #ff4054;
    font-size: 12px;
}

.container {
    max-width: 1150px;
    margin: auto;
    padding: 45px 25px;
}

.welcome {
    padding: 35px;
    background: linear-gradient(120deg, #260910, #10090b);
    border: 1px solid #762033;
    border-radius: 18px;
    margin-bottom: 30px;
}

.tag {
    color: #ff5368;
    font-size: 12px;
    letter-spacing: 3px;
}

.welcome h1 {
    font-size: clamp(30px, 5vw, 48px);
    margin: 15px 0;
}

.welcome p {
    color: #bcaeb0;
}

.stats {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 16px;
    margin-bottom: 45px;
}

.card, .department {
    background: #120d0f;
    border: 1px solid #402029;
    border-radius: 14px;
    padding: 23px;
}

.card span {
    font-size: 11px;
    color: #bda9ad;
}

.card h2 {
    margin-top: 15px;
    color: #ff4057;
    font-size: 26px;
}

.departments h2,
.commands h2 {
    color: #ff4057;
    margin-bottom: 20px;
}

.department-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
}

.department {
    transition: 0.2s;
}

.department:hover {
    border-color: #ff354c;
    transform: translateY(-3px);
}

.symbol {
    font-size: 30px;
    margin-bottom: 15px;
}

.department h3 {
    color: #ff4057;
}

.department p {
    color: #aa999d;
    margin-top: 8px;
}

.commands {
    margin-top: 45px;
}

.command {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    padding: 17px;
    margin-bottom: 10px;
    border-radius: 10px;
    background: #120d0f;
    border: 1px solid #402029;
}

.command code {
    color: #ff4057;
}

.command span {
    color: #bcaeb0;
}

footer {
    text-align: center;
    color: #76656a;
    padding: 25px;
    border-top: 1px solid #32151d;
    font-size: 11px;
}

@media (max-width: 700px) {
    .stats {
        grid-template-columns: repeat(2, 1fr);
    }

    .department-grid {
        grid-template-columns: 1fr;
    }

    .topbar {
        padding: 18px;
    }
}

@media (max-width: 380px) {
    .stats {
        grid-template-columns: 1fr;
    }

    .command {
        flex-direction: column;
    }
}

async function updateDashboard() {
    const connection = document.getElementById("connection");

    try {
        const response = await fetch("/api/status");

        if (!response.ok) {
            throw new Error("API unavailable");
        }

        const data = await response.json();

        document.getElementById("botStatus").textContent =
            data.online ? "ONLINE" : "OFFLINE";

        document.getElementById("guildCount").textContent =
            data.guilds;

        document.getElementById("applicationCount").textContent =
            data.applications;

        document.getElementById("pendingCount").textContent =
            data.pending;

        connection.textContent =
            data.online ? "● CONNECTED" : "● OFFLINE";

    } catch (error) {
        connection.textContent = "● CONNECTION ERROR";
        document.getElementById("botStatus").textContent =
            "OFFLINE";
    }
}

updateDashboard();
setInterval(updateDashboard, 15000);
MUENCHEN-RP-VC/
│
├── src/
│   ├── index.js
│   ├── commands.js
│   ├── storage.js
│   ├── roblox.js
│   └── oauth.js
│
├── public/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── roblox.html
│
├── data/
│   ├── applications.json
│   └── accounts.json
│
├── .env
├── .gitignore
└── package.json
const crypto = require("node:crypto");

const AUTH_URL =
    "https://apis.roblox.com/oauth/v1/authorize";

const TOKEN_URL =
    "https://apis.roblox.com/oauth/v1/token";

const USERINFO_URL =
    "https://apis.roblox.com/oauth/v1/userinfo";

function randomString(bytes = 32) {
    return crypto.randomBytes(bytes).toString("base64url");
}

function createPKCE() {
    const verifier = randomString(48);

    const challenge = crypto
        .createHash("sha256")
        .update(verifier)
        .digest("base64url");

    return { verifier, challenge };
}

function createAuthorizationURL(state, verifier) {
    const challenge = crypto
        .createHash("sha256")
        .update(verifier)
        .digest("base64url");

    const params = new URLSearchParams({
        client_id: process.env.ROBLOX_CLIENT_ID,
        redirect_uri: process.env.ROBLOX_REDIRECT_URI,
        response_type: "code",
        scope: "openid profile",
        state,
        code_challenge: challenge,
        code_challenge_method: "S256"
    });

    return `${AUTH_URL}?${params.toString()}`;
}

async function exchangeCode(code, verifier) {
    const body = new URLSearchParams({
        grant_type: "authorization_code",
        code,
        client_id: process.env.ROBLOX_CLIENT_ID,
        client_secret: process.env.ROBLOX_CLIENT_SECRET,
        redirect_uri: process.env.ROBLOX_REDIRECT_URI,
        code_verifier: verifier
    });

    const response = await fetch(TOKEN_URL, {
        method: "POST",
        headers: {
            "Content-Type": "application/x-www-form-urlencoded"
        },
        body
    });

    if (!response.ok) {
        throw new Error("Roblox token exchange failed");
    }

    return response.json();
}

async function getRobloxUser(accessToken) {
    const response = await fetch(USERINFO_URL, {
        headers: {
            Authorization: `Bearer ${accessToken}`
        }
    });

    if (!response.ok) {
        throw new Error("Roblox user lookup failed");
    }

    const user = await response.json();

    if (!/^\d+$/.test(String(user.sub || ""))) {
        throw new Error("Invalid Roblox user ID");
    }

    if (!user.preferred_username) {
        throw new Error("Roblox username unavailable");
    }

    return {
        id: String(user.sub),
        username: user.preferred_username,
        displayName: user.name || user.preferred_username,
        profile: user.profile || null,
        picture: user.picture || null
    };
}

module.exports = {
    createPKCE,
    createAuthorizationURL,
    exchangeCode,
    getRobloxUser
};

# Existing Discord settings remain unchanged

SESSION_SECRET=HIER_EIN_LANGER_ZUFAELLIGER_GEHEIMTEXT

ROBLOX_CLIENT_ID=DEINE_ROBLOX_CLIENT_ID
ROBLOX_CLIENT_SECRET=DEIN_ROBLOX_CLIENT_SECRET

ROBLOX_REDIRECT_URI=http://localhost:3000/auth/roblox/callback

WEBSITE_URL=http://localhost:3000
npm install express-session express-rate-limit helmet
const fs = require("node:fs");
const path = require("node:path");

const DATA_DIR = path.join(__dirname, "../data");

function readFile(name) {
    fs.mkdirSync(DATA_DIR, { recursive: true });

    const file = path.join(DATA_DIR, name);

    if (!fs.existsSync(file)) {
        fs.writeFileSync(file, "{}");
    }

    return JSON.parse(fs.readFileSync(file, "utf8"));
}

function writeFile(name, data) {
    fs.mkdirSync(DATA_DIR, { recursive: true });

    const file = path.join(DATA_DIR, name);
    const temp = file + ".tmp";

    fs.writeFileSync(temp, JSON.stringify(data, null, 2));
    fs.renameSync(temp, file);
}

module.exports = {
    loadApplications: () => readFile("applications.json"),
    saveApplications: data => writeFile("applications.json", data),

    loadAccounts: () => readFile("accounts.json"),
    saveAccounts: data => writeFile("accounts.json", data)
};

const crypto = require("node:crypto");
const session = require("express-session");
const rateLimit = require("express-rate-limit");
const helmet = require("helmet");

const {
    loadAccounts,
    saveAccounts
} = require("./storage");

const {
    createAuthorizationURL,
    exchangeCode,
    getRobloxUser
} = require("./roblox");

new SlashCommandBuilder()
    .setName("link")
    .setDescription("Verknüpfe deinen Roblox-Account."),

new SlashCommandBuilder()
    .setName("unlink")
    .setDescription("Trenne deinen Roblox-Account.")

const path = require("node:path");

// Step 1: Redeem one-time Discord code.
app.post(
    "/api/link/claim",
    linkLimiter,
    sameOrigin,
    async (req, res) => {
        try {
            const code = String(req.body.code || "")
                .trim()
                .toUpperCase();

            if (!/^[A-F0-9]{8}$/.test(code)) {
                return res.status(400).json({
                    error: "Ungültiger Verbindungscode."
                });
            }

            const key = hashCode(code);
            const entry = pendingLinks.get(key);

            if (!entry || entry.expiresAt < Date.now()) {
                pendingLinks.delete(key);

                return res.status(400).json({
                    error: "Code ungültig oder abgelaufen."
                });
            }

            const accounts = loadAccounts();

            if (accounts[entry.discordId]) {
                pendingLinks.delete(key);

                return res.status(409).json({
                    error: "Discord-Account bereits verknüpft."
                });
            }

            // Consume code before establishing session.
            pendingLinks.delete(key);

            await new Promise((resolve, reject) => {
                req.session.regenerate(err =>
                    err ? reject(err) : resolve()
                );
            });

            req.session.discordId = entry.discordId;

            res.json({
                success: true,
                message: "Discord erfolgreich verbunden."
            });

        } catch (error) {
            console.error(error);
            res.status(500).json({
                error: "Verbindung fehlgeschlagen."
            });
        }
    }
);

// Step 2: Start Roblox OAuth.
app.get("/auth/roblox", requireLogin, (req, res) => {
    const accounts = loadAccounts();

    if (accounts[req.session.discordId]) {
        return res.status(409).send(
            "Ein Roblox-Account ist bereits verbunden."
        );
    }

    const state = crypto.randomBytes(32).toString("hex");

    const { verifier } = require("./roblox")
        .createPKCE();

    req.session.oauthState = state;
    req.session.codeVerifier = verifier;

    req.session.save(err => {
        if (err) {
            return res.status(500).send("Session-Fehler.");
        }

        res.redirect(
            createAuthorizationURL(state, verifier)
        );
    });
});

// Step 3: Roblox OAuth callback.
app.get(
    "/auth/roblox/callback",
    requireLogin,
    async (req, res) => {
        try {
            const { code, state, error } = req.query;

            if (error) {
                return res.status(400).send(
                    "Roblox-Autorisierung wurde abgebrochen."
                );
            }

            if (
                !code ||
                typeof code !== "string" ||
                !state ||
                typeof state !== "string" ||
                !req.session.oauthState ||
                state !== req.session.oauthState ||
                !req.session.codeVerifier
            ) {
                return res.status(400).send(
                    "Ungültige OAuth-Anfrage."
                );
            }

            const discordId = req.session.discordId;
            const verifier = req.session.codeVerifier;

            // Prevent callback replay.
            delete req.session.oauthState;
            delete req.session.codeVerifier;

            await new Promise((resolve, reject) => {
                req.session.save(err =>
                    err ? reject(err) : resolve()
                );
            });

            const tokens = await exchangeCode(code, verifier);
            const robloxUser = await getRobloxUser(
                tokens.access_token
            );

            const accounts = loadAccounts();

            if (accounts[discordId]) {
                return res.status(409).send(
                    "Discord-Account bereits verknüpft."
                );
            }

            const duplicate = Object.values(accounts).some(
                account => account.robloxId === robloxUser.id
            );

            if (duplicate) {
                return res.status(409).send(
                    "Dieser Roblox-Account ist bereits verknüpft."
                );
            }

            accounts[discordId] = {
                discordId,
                robloxId: robloxUser.id,
                username: robloxUser.username,
                displayName: robloxUser.displayName,
                profile: robloxUser.profile,
                linkedAt: new Date().toISOString()
            };

            saveAccounts(accounts);

            res.redirect("/roblox.html?linked=1");

        } catch (error) {
            console.error("Roblox linking error:", error);

            res.status(500).send(
                "Die Roblox-Verknüpfung konnte nicht abgeschlossen werden."
            );
        }
    }
);

// Step 4: Get current linked account.
app.get("/api/roblox/me", requireLogin, (req, res) => {
    const accounts = loadAccounts();

    res.json({
        account: accounts[req.session.discordId] || null
    });
});

// Step 5: Unlink current account.
app.post(
    "/api/roblox/unlink",
    requireLogin,
    sameOrigin,
    (req, res) => {
        const accounts = loadAccounts();

        delete accounts[req.session.discordId];
        saveAccounts(accounts);

        res.json({ success: true });
    }
);

// Serve website.
app.use(express.static(
    path.join(__dirname, "../public")
));

if (interaction.commandName === "link") {
    const accounts = loadAccounts();

    if (accounts[interaction.user.id]) {
        return interaction.reply({
            content: "Du hast bereits einen Roblox-Account verknüpft.",
            ephemeral: true
        });
    }

    const code = issueLinkCode(interaction.user.id);

    return interaction.reply({
        content:
            `Dein einmaliger Roblox-Verbindungscode:\n\n` +
            `**${code}**\n\n` +
            `Gib ihn auf der offiziellen München-RP-VC-Website ein.\n` +
            `Der Code ist 10 Minuten gültig. Teile ihn nicht.`,
        ephemeral: true
    });
}

if (interaction.commandName === "unlink") {
    const accounts = loadAccounts();

    if (!accounts[interaction.user.id]) {
        return interaction.reply({
            content: "Du hast keinen Roblox-Account verknüpft.",
            ephemeral: true
        });
    }

    delete accounts[interaction.user.id];
    saveAccounts(accounts);

    return interaction.reply({
        content: "Deine Roblox-Verknüpfung wurde entfernt.",
        ephemeral: true
    });
}

const pendingLinks = new Map();

function hashCode(code) {
    return crypto
        .createHash("sha256")
        .update(code)
        .digest("hex");
}

function generateLinkCode() {
    return crypto.randomBytes(4).toString("hex").toUpperCase();
}

const app = express();

app.set("trust proxy", 1);

app.use(helmet({
    contentSecurityPolicy: {
        directives: {
            defaultSrc: ["'self'"],
            scriptSrc: ["'self'"],
            styleSrc: ["'self'"],
            imgSrc: ["'self'", "data:", "https:"],
            connectSrc: ["'self'"],
            objectSrc: ["'none'"],
            frameAncestors: ["'none'"]
        }
    }
}));

app.use(express.json({ limit: "10kb" }));

app.use(session({
    name: "muenchen.sid",
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
        httpOnly: true,
        secure: process.env.NODE_ENV === "production",
        sameSite: "lax",
        maxAge: 30 * 60 * 1000
    }
}));

const linkLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: 10,
    standardHeaders: true,
    legacyHeaders: false
});

function requireLogin(req, res, next) {
    if (!req.session.discordId) {
        return res.status(401).json({
            error: "Bitte zuerst Discord verbinden."
        });
    }

    next();
}

function sameOrigin(req, res, next) {
    const origin = req.get("origin");

    if (origin && origin !== process.env.WEBSITE_URL) {
        return res.status(403).json({
            error: "Ungültige Anfrage."
        });
    }

    next();
}

// Temporary codes expire after 10 minutes.
function cleanExpiredCodes() {
    const now = Date.now();

    for (const [hash, entry] of pendingLinks) {
        if (entry.expiresAt < now) {
            pendingLinks.delete(hash);
        }
    }
}

function issueLinkCode(discordId) {
    cleanExpiredCodes();

    // Only one outstanding code per Discord account.
    for (const [hash, entry] of pendingLinks) {
        if (entry.discordId === discordId) {
            pendingLinks.delete(hash);
        }
    }

    const code = generateLinkCode();

    pendingLinks.set(hashCode(code), {
        discordId,
        expiresAt: Date.now() + 10 * 60 * 1000
    });

    return code;
}

const form = document.getElementById("claimForm");
const message = document.getElementById("claimMessage");
const connect = document.getElementById("robloxConnect");
const accountStatus = document.getElementById("accountStatus");
const unlinkButton = document.getElementById("unlinkButton");

async function loadAccount() {
    try {
        const response = await fetch("/api/roblox/me");

        if (response.status === 401) {
            accountStatus.textContent =
                "Bitte zuerst deinen Discord-Code eingeben.";
            return;
        }

        if (!response.ok) {
            throw new Error("Status unavailable");
        }

        const data = await response.json();

        if (data.account) {
            accountStatus.innerHTML = "";

            const username = document.createElement("h3");
            username.textContent =
                data.account.displayName;

            const id = document.createElement("p");
            id.textContent =
                "Roblox-ID: " + data.account.robloxId;

            const status = document.createElement("p");
            status.textContent = "● VERKNÜPFT";

            accountStatus.append(username, id, status);

            unlinkButton.hidden = false;
            connect.hidden = true;
        } else {
            accountStatus.textContent =
                "Noch kein Roblox-Konto verbunden.";
        }
    } catch {
        accountStatus.textContent =
            "Verbindungsfehler.";
    }
}

form.addEventListener("submit", async event => {
    event.preventDefault();

    message.textContent = "Verbindung wird geprüft...";

    const code = document
        .getElementById("linkCode")
        .value
        .trim()
        .toUpperCase();

    try {
        const response = await fetch("/api/link/claim", {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({ code })
        });

        const result = await response.json();

        if (!response.ok) {
            throw new Error(result.error);
        }

        message.textContent = result.message;
        form.hidden = true;
        connect.hidden = false;

    } catch (error) {
        message.textContent =
            error.message || "Verbindung fehlgeschlagen.";
    }
});

unlinkButton.addEventListener("click", async () => {
    if (!confirm("Roblox-Verknüpfung wirklich trennen?")) {
        return;
    }

    try {
        const response = await fetch("/api/roblox/unlink", {
            method: "POST"
        });

        if (!response.ok) {
            throw new Error("Unlink failed");
        }

        unlinkButton.hidden = true;
        await loadAccount();

    } catch {
        message.textContent =
            "Verbindung konnte nicht getrennt werden.";
    }
});

const params = new URLSearchParams(location.search);

if (params.get("linked") === "1") {
    message.textContent =
        "Roblox wurde erfolgreich verknüpft.";
    history.replaceState({}, "", "/roblox.html");
}

loadAccount();

.link-card {
    margin-bottom: 25px;
    text-align: center;
}

.link-card h2 {
    color: #ff4057;
    margin-bottom: 15px;
}

.description {
    color: #bcaeb0;
    line-height: 1.6;
    margin: 15px 0;
}

#claimForm {
    display: flex;
    flex-direction: column;
    gap: 14px;
    margin-top: 25px;
}

#claimForm label {
    color: #ff5368;
    font-size: 12px;
    text-align: left;
}

#claimForm input {
    width: 100%;
    padding: 16px;
    background: #080808;
    color: white;
    border: 1px solid #762033;
    border-radius: 10px;
    text-align: center;
    font-size: 20px;
    letter-spacing: 4px;
}

.primary,
.danger,
.button-link {
    display: inline-block;
    border: 1px solid #e52b43;
    border-radius: 10px;
    padding: 15px;
    color: white;
    background: #a90020;
    text-decoration: none;
    font-weight: bold;
    cursor: pointer;
    transition: 0.2s;
}

.primary:hover,
.button-link:hover {
    background: #e51d39;
    box-shadow: 0 0 18px #a9002055;
}

.danger {
    background: #260910;
    margin-top: 15px;
}

.message {
    margin-top: 15px;
    color: #ff5368;
}

[hidden] {
    display: none !important;
}

.back {
    color: #ff5368;
    text-decoration: none;
    font-size: 12px;
}

app.listen(PORT, () => {
    console.log("MÜNCHEN RP VC ONLINE");
    console.log("Website: " + process.env.WEBSITE_URL);
    console.log("Roblox OAuth: READY");
});
