/**
 * BA LANG YOUTH ARENA - V4.3.0 SIMPLIFIED COMPETITION OPERATIONS
 * Backend quan tri, du lieu, nhan dien website, the le du thi va giam sat an toan thi.
 * Nen tang: Google Apps Script HTML Service + Google Sheets + Drive API REST (drive.file).
 *
 * Luu y: Day la bo ma nguon khoi tao va van hanh backend. Can chay
 * initializeSystem() trong Apps Script editor truoc khi mo Web App.
 */

var APP = {
  NAME: 'BA LANG YOUTH ARENA 2027',
  VERSION: '4.3.0',
  TZ: 'Asia/Ho_Chi_Minh',
  SESSION_TTL: 21600,
  ADMIN_FAIL_LIMIT: 8,
  ADMIN_LOCK_SECONDS: 900,
  PRIVACY_NOTICE_VERSION: 'BA-LANG-PRIVACY-DRAFT-3.4',
  LOAD_TEST_MAX: 28,
  MAX_NAME: 120,
  DEFAULT_QUESTIONS_PER_ROUND: 10,
  MIN_QUESTIONS_PER_ROUND: 5,
  MAX_QUESTIONS_PER_ROUND: 50
};

var SCHEMAS = {
  Settings: ['key', 'value', 'updated_at'],
  Rounds: ['round_no', 'title', 'scheduled_at', 'duration_seconds', 'status', 'leaderboard_published', 'prediction_open', 'actual_perfect_count', 'question_count', 'updated_at', 'description', 'end_at'],
  Participants: ['participant_id', 'full_name', 'dob', 'unit', 'phone', 'status', 'privacy_consent_at', 'privacy_notice_version', 'session_version', 'code_salt', 'code_hash', 'created_at', 'approved_at', 'last_login_at', 'notes', 'contact_data_purged_at', 'identity_data_anonymized_at', 'username', 'password_salt', 'password_hash', 'account_status', 'phone_verified_at', 'otp_requested_at', 'account_created_at', 'password_reset_requested_at', 'registration_ticket_hash', 'account_migration_v376_at', 'award_eligible', 'award_eligibility_reason', 'award_verified_at', 'registration_source'],
  ParticipantConsents: ['consent_id', 'participant_id', 'notice_version', 'consent_at', 'source', 'status', 'created_at', 'updated_at'],
  Questions: ['question_id', 'round_no', 'is_spare', 'status', 'difficulty', 'question_text', 'option_a', 'option_b', 'option_c', 'option_d', 'correct_option', 'explanation', 'source', 'created_at', 'updated_at'],
  Attempts: ['attempt_id', 'participant_id', 'round_no', 'question_ids_json', 'option_orders_json', 'started_at', 'deadline_at', 'submitted_at', 'status', 'answers_json', 'score', 'correct_count', 'application_correct_count', 'time_taken_seconds', 'suspicious_flags', 'answers_updated_at', 'answers_revision', 'last_seen_at', 'session_version', 'security_review_status', 'security_review_note', 'security_reviewed_by', 'security_reviewed_at', 'receipt_code', 'submission_source'],
  ExamEvents: ['event_id', 'participant_id', 'attempt_id', 'round_no', 'event_type', 'event_at', 'duration_ms', 'detail', 'review_status'],
  Predictions: ['prediction_id', 'participant_id', 'round_no', 'predicted_perfect_count', 'created_at', 'updated_at', 'locked'],
  Certificates: ['certificate_id', 'participant_id', 'serial_no', 'award_title', 'issue_date', 'status', 'drive_file_id', 'verification_token', 'created_at'],
  AuditLogs: ['log_id', 'timestamp', 'actor', 'action', 'entity_type', 'entity_id', 'detail'],
  PrivacyNotices: ['notice_version', 'notice_json', 'published_at', 'created_by', 'status'],
  LoadTestResults: ['run_id', 'request_no', 'started_at', 'completed_at', 'duration_ms', 'lock_wait_ms', 'status', 'detail'],
  SiteConfigVersions: ['version', 'config_json', 'published_at', 'published_by', 'summary', 'status', 'rollback_detail'],
  Competitions: ['competition_id', 'code', 'title', 'year', 'organizer', 'description', 'registration_start_at', 'registration_end_at', 'status', 'created_at', 'updated_at', 'created_by', 'activated_at', 'archived_at', 'template_competition_id', 'rounds_count', 'workspace_version']
};

// Contest-scoped tables are transparently routed to an isolated sheet workspace.
// Participant accounts and audit logs remain shared across competitions; consent notices are isolated per contest.
var COMPETITION_SCOPED_TABLES_ = ['Settings', 'Rounds', 'Questions', 'Attempts', 'ExamEvents', 'Predictions', 'Certificates', 'SiteConfigVersions', 'PrivacyNotices', 'ParticipantConsents'];

var ROUND_SEED = [
  [1, 'Dấu ấn lịch sử', '2027-03-03T19:30:00+07:00', 720, 'DRAFT', false, false, 0, 10, 'Lịch sử hình thành, phát triển và truyền thống vẻ vang của Đoàn TNCS Hồ Chí Minh.', '2027-03-03T21:00:00+07:00'],
  [2, 'Bác Hồ với thanh niên', '2027-03-10T19:30:00+07:00', 720, 'DRAFT', false, false, 0, 10, 'Cuộc đời, sự nghiệp, tư tưởng và tình cảm của Chủ tịch Hồ Chí Minh dành cho thế hệ trẻ.', '2027-03-10T21:00:00+07:00'],
  [3, 'Người đoàn viên bản lĩnh', '2027-03-17T19:30:00+07:00', 720, 'DRAFT', false, false, 0, 10, 'Điều lệ Đoàn, quyền, nhiệm vụ và trách nhiệm của người đoàn viên.', '2027-03-17T21:00:00+07:00'],
  [4, 'Khát vọng tuổi trẻ', '2027-03-24T19:30:00+07:00', 720, 'DRAFT', false, false, 0, 10, 'Thanh niên thời đại mới, chuyển đổi số, tình nguyện, bảo vệ môi trường và xây dựng quê hương.', '2027-03-24T21:00:00+07:00']
];

function doGet() {
  return HtmlService.createHtmlOutputFromFile('Index').setTitle(APP.NAME);
}

/** Endpoint REST chi danh rieng cho kiem thu tai co xac thuc bang bi mat chi luu trong Script Properties. */
function doPost(e) {
  try {
    var body = e && e.postData && e.postData.contents ? JSON.parse(e.postData.contents) : {};
    if (body.action !== 'loadTestProbe') return jsonOutput_({ ok: false, error: 'Endpoint khong ho tro thao tac nay.' });
    var props = PropertiesService.getScriptProperties();
    var expected = props.getProperty('LOAD_TEST_SECRET_HASH') || '';
    var runId = String(body.runId || '');
    var activeRun = props.getProperty('ACTIVE_LOAD_TEST_RUN_ID') || '';
    var expires = Number(props.getProperty('ACTIVE_LOAD_TEST_EXPIRES') || 0);
    if (!expected || !body.secret || secretHash_(String(body.secret), 'loadtest') !== expected || !runId || runId !== activeRun || Date.now() > expires) {
      return jsonOutput_({ ok: false, error: 'Yeu cau kiem thu khong duoc uy quyen.' });
    }
    var started = Date.now();
    assertInitialized_();
    var dbReadStart = Date.now();
    var roundsCount = Math.max(0, getSheet_('Rounds').getLastRow() - 1);
    var attemptsCount = Math.max(0, getSheet_('Attempts').getLastRow() - 1);
    var participantsCount = Math.max(0, getSheet_('Participants').getLastRow() - 1);
    var questionsCount = Math.max(0, getSheet_('Questions').getLastRow() - 1);
    var sheetReadMs = Date.now() - dbReadStart;
    var lock = LockService.getScriptLock();
    var lockStart = Date.now();
    lock.waitLock(20000);
    var lockWaitMs = Date.now() - lockStart;
    try {
      var finished = Date.now();
      appendObject_('LoadTestResults', {
        run_id: runId, request_no: Number(body.requestNo || 0), started_at: new Date(started).toISOString(),
        completed_at: new Date(finished).toISOString(), duration_ms: finished - started, lock_wait_ms: lockWaitMs,
        status: 'OK', detail: 'sheetReadMs=' + sheetReadMs + '; rounds=' + roundsCount + '; attempts=' + attemptsCount + '; participants=' + participantsCount + '; questions=' + questionsCount
      });
      return jsonOutput_({ ok: true, runId: runId, requestNo: Number(body.requestNo || 0), durationMs: finished - started, sheetReadMs: sheetReadMs, lockWaitMs: lockWaitMs, roundsCount: roundsCount, attemptsCount: attemptsCount, participantsCount: participantsCount, questionsCount: questionsCount });
    } finally { lock.releaseLock(); }
  } catch (err) {
    return jsonOutput_({ ok: false, error: String(err && err.message || err) });
  }
}

/** Chay thu cong 1 lan trong Apps Script editor. Tao Sheets, du lieu mau va mat khau quan tri ban dau. */
/**
 * Khoi tao he thong an toan, co the chay lai neu bi gian doan.
 * Chay thu cong mot lan trong Apps Script editor. Neu lan truoc da tao Sheets
 * nhung chua hoan tat, ham se tai su dung SPREADSHEET_ID da luu, khong tao DB moi.
 */
function initializeSystem() {
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  var props = PropertiesService.getScriptProperties();
  var ss = null;
  var generatedAdminPassword = '';
  try {
    if (props.getProperty('SYSTEM_INITIALIZED') === '1') {
      return { ok: false, message: 'He thong da duoc khoi tao truoc do. Khong tao lai de tranh mat du lieu.', spreadsheetUrl: props.getProperty('SPREADSHEET_URL') };
    }

    props.setProperty('SYSTEM_INIT_STATE', 'IN_PROGRESS');
    var spreadsheetId = String(props.getProperty('SPREADSHEET_ID') || '').trim();
    if (spreadsheetId) {
      // Resume a previous interrupted initialization instead of creating another spreadsheet.
      ss = SpreadsheetApp.openById(spreadsheetId);
      if (!props.getProperty('SPREADSHEET_URL')) props.setProperty('SPREADSHEET_URL', ss.getUrl());
    } else {
      ss = SpreadsheetApp.create('BA LANG YOUTH ARENA 2027 - DATABASE');
      // Persist the database ID immediately so a later retry can resume safely.
      props.setProperties({ SPREADSHEET_ID: ss.getId(), SPREADSHEET_URL: ss.getUrl(), SYSTEM_INIT_STATE: 'IN_PROGRESS' });
    }

    ensureSchema_(ss);
    seedRounds_(ss);
    seedQuestions_(ss);
    seedDefaultSettings_(ss);

    var adminSalt = props.getProperty('ADMIN_PASSWORD_SALT');
    var adminHash = props.getProperty('ADMIN_PASSWORD_HASH');
    if (!adminSalt || !adminHash) {
      generatedAdminPassword = Utilities.getUuid().replace(/-/g, '') + Utilities.getUuid().replace(/-/g, '').substring(0, 12);
      adminSalt = Utilities.getUuid();
      adminHash = secretHash_(generatedAdminPassword, adminSalt);
    }
    var sessionVersion = Number(props.getProperty('ADMIN_SESSION_VERSION') || 1);
    if (!Number.isInteger(sessionVersion) || sessionVersion < 1) sessionVersion = 1;

    props.setProperties({
      ADMIN_PASSWORD_SALT: adminSalt,
      ADMIN_PASSWORD_HASH: adminHash,
      ADMIN_SESSION_VERSION: String(sessionVersion),
      SYSTEM_INITIALIZED: '1',
      SYSTEM_INIT_STATE: 'COMPLETE',
      SYSTEM_VERSION: APP.VERSION
    });
    // Fresh installations start with an isolated default competition workspace.
    bootstrapInitialCompetitionWorkspace_(ss);

    audit_('SYSTEM', 'INITIALIZE', 'SYSTEM', 'v' + APP.VERSION, 'Khoi tao/hoan tat co so du lieu. Co the tiep tuc tu database da tao neu lan truoc bi gian doan.');
    Logger.log('KHOI TAO THANH CONG');
    Logger.log('DATABASE: ' + ss.getUrl());
    if (generatedAdminPassword) {
      Logger.log('MAT KHAU QUAN TRI BAN DAU (CHI HIEN THI LAN NAY): ' + generatedAdminPassword);
      Logger.log('Hay sao chep mat khau va luu noi an toan. Khong chia se trong nhom chat cong khai.');
    } else {
      Logger.log('Mat khau quan tri da ton tai tu lan chay truoc; khong tao hoac hien thi lai mat khau.');
    }
    return { ok: true, spreadsheetUrl: ss.getUrl(), message: generatedAdminPassword ? 'Da khoi tao co so du lieu. Xem Execution log de lay mat khau quan tri ban dau.' : 'Da hoan tat khoi tao tiep tu database da co. Khong tao database moi.' };
  } catch (err) {
    try { props.setProperty('SYSTEM_INIT_STATE', 'FAILED'); } catch (ignored) {}
    var dbUrl = props.getProperty('SPREADSHEET_URL') || '';
    Logger.log('KHOI TAO CHUA HOAN TAT: ' + String(err && err.message || err));
    if (dbUrl) Logger.log('Database da tao va duoc giu nguyen de thu lai: ' + dbUrl);
    throw new Error('Khoi tao chua hoan tat: ' + String(err && err.message || err) + '. Du lieu va SPREADSHEET_ID da luu duoc giu nguyen. Hay kiem tra quyen truy cap va chay lai initializeSystem(); he thong se tiep tuc tren database hien co, khong tao ban sao moi.');
  } finally {
    lock.releaseLock();
  }
}

/**
 * Khoi phuc mat khau quan tri neu bi mat.
 * Chi chay thu cong trong Apps Script editor, KHONG goi tu trinh duyet.
 * Ham ket thuc bang dau gach duoi nen khong duoc google.script.run cong khai.
 */
function resetAdminPasswordFromEditor_() {
  assertInitialized_();
  var lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    var password = Utilities.getUuid().replace(/-/g, '') + Utilities.getUuid().replace(/-/g, '').substring(0, 16);
    var salt = Utilities.getUuid();
    var props = PropertiesService.getScriptProperties();
    var nextSessionVersion = Number(props.getProperty('ADMIN_SESSION_VERSION') || 1) + 1;
    props.setProperties({ ADMIN_PASSWORD_SALT: salt, ADMIN_PASSWORD_HASH: secretHash_(password, salt), ADMIN_SESSION_VERSION: String(nextSessionVersion) });
    audit_('SCRIPT_EDITOR', 'RESET_ADMIN_PASSWORD', 'SYSTEM', 'ADMIN', 'Dat lai mat khau quan tri tu Apps Script editor; tat ca phien BTC cu da bi thu hoi.');
    Logger.log('MAT KHAU QUAN TRI MOI (CHI HIEN THI LAN NAY): ' + password);
    return 'Da tao mat khau moi va thu hoi tat ca phien BTC cu. Hay xem Execution log va luu an toan.';
  } finally { lock.releaseLock(); }
}

function getPublicConfig() {
  assertInitialized_();
  var rounds = readRows_('Rounds').map(function (r) { return publicRound_(r); });
  var notice = getPublishedPrivacyNotice_();
  var siteConfig = publicSiteConfig_(getPublishedSiteConfig_());
  return { appName: siteConfig.siteName || APP.NAME, version: APP.VERSION, competition: publicActiveCompetition_(), siteConfig: siteConfig, rounds: rounds, registrationEnabled: !!notice, registrationWindow: registrationWindowState_(), phoneVerificationReady: getPhoneVerificationProviderStatus().configured, privacyNotice: notice || null };
}

function publicSiteConfig_(source) {
  source = source || defaultSiteConfig_();
  return {
    siteName: String(source.siteName || ''), competitionTitle: String(source.competitionTitle || ''),
    heroTitleLine1: String(source.heroTitleLine1 || ''), heroTitleLine2: String(source.heroTitleLine2 || ''),
    organizationName: String(source.organizationName || ''), slogan: String(source.slogan || ''),
    heroDescription: String(source.heroDescription || ''), eventLabel: String(source.eventLabel || ''),
    anniversaryText: String(source.anniversaryText || ''), anniversaryEnabled: (Number(source.anniversaryNumberManual !== undefined ? source.anniversaryNumberManual : source.anniversaryNumber || 0) > 0) || !!String(source.anniversaryText || '').trim(), anniversaryMode: 'MANUAL', anniversaryNumber: Math.max(0, Number(source.anniversaryNumberManual !== undefined ? source.anniversaryNumberManual : source.anniversaryNumber || 0)), anniversaryNumberManual: Math.max(0, Number(source.anniversaryNumberManual !== undefined ? source.anniversaryNumberManual : source.anniversaryNumber || 0)), anniversaryLabel: String(source.anniversaryLabel || 'NĂM TUỔI TRẺ'), anniversaryAuto: false, resultAnnouncementAt: String(source.resultAnnouncementAt || ''), footerText: String(source.footerText || ''),
    rulesPageTitle: String(source.rulesPageTitle || ''), rulesIntro: String(source.rulesIntro || ''),
    rulesAudience: String(source.rulesAudience || ''), rulesAttempt: String(source.rulesAttempt || ''),
    rulesGeneralText: String(source.rulesGeneralText || ''), rulesStepsText: String(source.rulesStepsText || ''),
    rulesScoringText: String(source.rulesScoringText || ''), rulesPredictionText: String(source.rulesPredictionText || ''),
    rulesTimingText: String(source.rulesTimingText || ''), rulesPublicationText: String(source.rulesPublicationText || ''),
    year: Number(source.year) || 2027, theme: source.theme || {},
    version: APP.VERSION, configVersion: String(source.version || getSetting_('SITE_CONFIG_VERSION') || 'SITE-DEFAULT-1'),
    publishedAt: String(source.publishedAt || ''),
    logoDataUrl: getSiteAssetDataUrl_(source.logoFileId),
    heroImageDataUrl: getSiteAssetDataUrl_(source.heroImageFileId)
  };
}

/** Central site configuration: draft preview is private to admins; only published config is sent to visitors. */
function adminGetSiteConfiguration(token) {
  requireAdmin_(token);
  var draft = getSiteConfigDraft_();
  draft.logoDataUrl = getSiteAssetDataUrl_(draft.logoFileId);
  draft.heroImageDataUrl = getSiteAssetDataUrl_(draft.heroImageFileId);
  var published = getPublishedSiteConfig_();
  published.logoDataUrl = getSiteAssetDataUrl_(published.logoFileId);
  published.heroImageDataUrl = getSiteAssetDataUrl_(published.heroImageFileId);
  var attempts = readRows_('Attempts');
  var questions = readRows_('Questions');
  var rounds = readRows_('Rounds').map(function (r) {
    var count = getRoundQuestionCount_(r);
    var roundNo = Number(r.round_no);
    var approved = questions.filter(function (q) { return Number(q.round_no) === roundNo && q.status === 'APPROVED' && !bool_(q.is_spare); }).length;
    var hasAttempts = attempts.some(function (a) { return Number(a.round_no) === roundNo; });
    return { roundNo: roundNo, title: r.title, description: r.description || '', scheduledAt: r.scheduled_at, endAt: r.end_at || '', questionCount: count, durationMinutes: Math.round(Number(r.duration_seconds || 0) / 60), approvedQuestionCount: approved, status: r.status, hasAttempts: hasAttempts, editable: r.status === 'DRAFT' && !hasAttempts };
  });
  return { draft: draft, published: published, publishedVersion: getSetting_('SITE_CONFIG_VERSION') || '0', publishedAt: published.publishedAt || '', rounds: rounds, activeCompetition: publicActiveCompetition_(), hasActiveAttempts: attempts.some(function (a) { return a.status === 'IN_PROGRESS'; }) };
}

function adminSaveSiteConfigurationDraft(token, form) {
  requireAdmin_(token);
  form = form || {};
  var current = getSiteConfigDraft_();
  var config = {
    siteName: cleanText_(form.siteName, 100),
    competitionTitle: cleanText_(form.competitionTitle, 140),
    heroTitleLine1: cleanText_(form.heroTitleLine1, 60),
    heroTitleLine2: cleanText_(form.heroTitleLine2, 80),
    organizationName: cleanText_(form.organizationName, 140),
    slogan: cleanText_(form.slogan, 180),
    heroDescription: cleanText_(form.heroDescription, 600),
    eventLabel: cleanText_(form.eventLabel, 140),
    anniversaryText: cleanText_(form.anniversaryText, 160),
    anniversaryEnabled: false,
    anniversaryMode: 'MANUAL',
    anniversaryNumberManual: Number(form.anniversaryNumberManual || 0),
    anniversaryNumber: Number(form.anniversaryNumberManual || 0),
    anniversaryLabel: cleanText_(form.anniversaryLabel || 'NĂM TUỔI TRẺ', 60),
    anniversaryAuto: false,
    eventLabelPrefix: '',
    resultAnnouncementAt: String(form.resultAnnouncementAt || '').trim(),
    footerText: cleanText_(form.footerText, 220),
    rulesPageTitle: cleanText_(form.rulesPageTitle, 120),
    rulesIntro: cleanMultilineText_(form.rulesIntro, 600),
    rulesAudience: cleanText_(form.rulesAudience, 240),
    rulesAttempt: cleanText_(form.rulesAttempt, 240),
    rulesGeneralText: cleanMultilineText_(form.rulesGeneralText, 1800),
    rulesStepsText: cleanMultilineText_(form.rulesStepsText, 2400),
    rulesScoringText: cleanMultilineText_(form.rulesScoringText, 2600),
    rulesPredictionText: cleanMultilineText_(form.rulesPredictionText, 2200),
    rulesTimingText: cleanMultilineText_(form.rulesTimingText, 1800),
    rulesPublicationText: cleanMultilineText_(form.rulesPublicationText, 1800),
    year: Number(form.year),
    theme: {
      primary: normalizeHexColor_(form.theme && form.theme.primary, '#2878D4'),
      secondary: normalizeHexColor_(form.theme && form.theme.secondary, '#159D9A'),
      accent: normalizeHexColor_(form.theme && form.theme.accent, '#DFA629'),
      background: normalizeHexColor_(form.theme && form.theme.background, '#F4F8FE')
    },
    logoFileId: current.logoFileId || '',
    heroImageFileId: current.heroImageFileId || '',
    rounds: normalizeSiteRoundDrafts_(form.rounds)
  };
  // V3.9.7: event and anniversary strings are always entered manually. No prefix/year auto-generation.
  if (!Number.isInteger(config.anniversaryNumberManual) || config.anniversaryNumberManual < 0 || config.anniversaryNumberManual > 999) throw new Error('Số năm kỷ niệm nhập tay phải từ 0 đến 999.');
  config.anniversaryMode = 'MANUAL';
  config.anniversaryAuto = false;
  config.anniversaryNumber = config.anniversaryNumberManual;
  config.anniversaryEnabled = config.anniversaryNumberManual > 0 || !!String(config.anniversaryText || '').trim();
  config.eventLabel = cleanText_(config.eventLabel, 140);
  if (!config.resultAnnouncementAt) config.resultAnnouncementAt = String(config.year) + '-03-26T18:00:00+07:00';
  else config.resultAnnouncementAt = normalizeScheduledAt_(config.resultAnnouncementAt);
  if (!config.siteName || !config.competitionTitle || !config.heroTitleLine1 || !config.heroTitleLine2 || !config.organizationName || !config.slogan || !config.heroDescription || !config.eventLabel || !config.footerText || !config.rulesPageTitle || !config.rulesIntro || !config.rulesAudience || !config.rulesAttempt || !config.rulesGeneralText || !config.rulesStepsText || !config.rulesScoringText || !config.rulesPredictionText || !config.rulesTimingText || !config.rulesPublicationText) throw new Error('Vui lòng điền đầy đủ thông tin nhận diện và nội dung thể lệ, hướng dẫn dự thi.');
  if (!Number.isInteger(config.year) || config.year < 2020 || config.year > 2100) throw new Error('Nam to chuc khong hop le.');
  var activeMeta = publicActiveCompetition_();
  if (activeMeta && Number(config.year) !== Number(activeMeta.year)) throw new Error('Năm tổ chức lấy theo cuộc thi đang kích hoạt. Nếu muốn đổi năm, hãy tạo cuộc thi mới trong mục Quản lý cuộc thi.');
  if (!Array.isArray(config.rounds) || config.rounds.length < 1 || config.rounds.length > 12) throw new Error('Cuộc thi cần có từ 1 đến 12 vòng thi.');
  setSetting_('SITE_CONFIG_DRAFT_JSON', JSON.stringify(config));
  var draftChanges = siteConfigChangeList_(current, config);
  if (draftChanges.length) auditSiteConfigChanges_(current, config, 'EDIT_SITE_CONFIG_DRAFT');
  else audit_('ADMIN', 'SAVE_SITE_CONFIG_DRAFT', 'SITE_CONFIG', 'DRAFT', 'Luu ban nhap; khong co truong cau hinh nao thay doi.');
  return { ok: true, message: 'Da luu ban nhap. Thay doi chua cong khai cho thi sinh.', draft: config, changedFields: draftChanges.map(function (x) { return x.label; }) };
}

function adminUploadSiteAsset(token, assetType, dataUrl, fileName) {
  requireAdmin_(token);
  if (['logo', 'hero'].indexOf(String(assetType)) < 0) throw new Error('Loai hinh anh khong hop le.');
  var match = /^data:(image\/(?:png|jpeg|webp));base64,([A-Za-z0-9+/=]+)$/.exec(String(dataUrl || ''));
  if (!match) throw new Error('Chi chap nhan anh PNG, JPG hoac WebP.');
  var bytes = Utilities.base64Decode(match[2]);
  var maxBytes = assetType === 'logo' ? 250 * 1024 : 900 * 1024;
  if (!bytes.length || bytes.length > maxBytes) throw new Error('Anh vuot dung luong cho phep (' + Math.round(maxBytes / 1024) + ' KB). Hay nen nho anh truoc khi tai len.');
  var mime = match[1];
  var safeName = cleanText_(fileName || (assetType + '.image'), 90).replace(/[^A-Za-z0-9._-]/g, '_');
  var blob = Utilities.newBlob(bytes, mime, 'BLYA_' + assetType.toUpperCase() + '_' + Date.now() + '_' + safeName);
  var fileId = driveApiCreatePrivateImageFile_(blob);
  var draft = getSiteConfigDraft_();
  if (assetType === 'logo') draft.logoFileId = fileId; else draft.heroImageFileId = fileId;
  setSetting_('SITE_CONFIG_DRAFT_JSON', JSON.stringify(draft));
  audit_('ADMIN', 'UPLOAD_SITE_ASSET', 'SITE_ASSET', assetType, 'Tai anh ' + assetType + ' len Drive, chi gan vao ban nhap.');
  return { ok: true, assetType: assetType, previewDataUrl: 'data:' + mime + ';base64,' + Utilities.base64Encode(bytes), message: 'Da tai anh len ban nhap; tep Drive van o che do rieng tu va chua cong khai cho den khi xuat ban cau hinh.' };
}

function adminClearSiteAsset(token, assetType) {
  requireAdmin_(token);
  if (['logo', 'hero'].indexOf(String(assetType)) < 0) throw new Error('Loai hinh anh khong hop le.');
  var draft = getSiteConfigDraft_();
  if (assetType === 'logo') draft.logoFileId = ''; else draft.heroImageFileId = '';
  setSetting_('SITE_CONFIG_DRAFT_JSON', JSON.stringify(draft));
  audit_('ADMIN', 'CLEAR_SITE_ASSET', 'SITE_ASSET', assetType, 'Go anh khoi ban nhap; anh da xuat ban truoc do khong bi xoa.');
  return { ok: true };
}

function adminPublishSiteConfiguration(token, confirmPublish) {
  requireAdmin_(token);
  if (confirmPublish !== true) throw new Error('Can xac nhan xuat ban cau hinh.');
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  var preparedVersion = '';
  var changedRounds = [];
  var previousPublishedRaw = '';
  var previousVersion = '';
  var previousPublished = null;
  var draft = null;
  var publishSummary = '';
  try {
    // Re-check the administrator session after waiting for the global write lock.
    requireAdmin_(token);
    assertSiteConfigVersionSchema_();
    if (readRows_('Attempts').some(function (a) { return a.status === 'IN_PROGRESS'; })) throw new Error('Khong the xuat ban cau hinh khi dang co thi sinh lam bai. Hay doi cac luot thi ket thuc.');
    draft = getSiteConfigDraft_();
    previousPublished = getPublishedSiteConfig_();
    previousPublishedRaw = getSetting_('SITE_CONFIG_PUBLISHED_JSON');
    previousVersion = getSetting_('SITE_CONFIG_VERSION');
    validateSiteConfig_(draft);
    var questions = readRows_('Questions');
    var attempts = readRows_('Attempts');

    draft.rounds.forEach(function (r) {
      var current = findById_('Rounds', 'round_no', String(r.roundNo));
      if (!current) throw new Error('Khong tim thay Vong ' + r.roundNo + '.');
      var hasAttempts = attempts.some(function (a) { return Number(a.round_no) === Number(r.roundNo); });
      var changed = String(current.title || '') !== r.title || String(current.description || '') !== r.description || String(current.scheduled_at || '') !== r.scheduledAt || String(current.end_at || '') !== r.endAt || getRoundQuestionCount_(current) !== r.questionCount || Math.round(Number(current.duration_seconds || 0) / 60) !== r.durationMinutes;
      if (changed && (current.status !== 'DRAFT' || hasAttempts)) throw new Error('Vong ' + r.roundNo + ' da mo/da co luot thi; khong duoc thay doi ten, mo ta, khung gio bat dau/ket thuc, so cau hoac thoi luong lam bai.');
      if (changed) {
        var approved = questions.filter(function (q) { return Number(q.round_no) === Number(r.roundNo) && q.status === 'APPROVED' && !bool_(q.is_spare); }).length;
        if (approved < r.questionCount) throw new Error('Vong ' + r.roundNo + ' dang cau hinh ' + r.questionCount + ' cau nhung chi co ' + approved + ' cau chinh thuc da duyet. Hay duyet du cau truoc khi xuat ban.');
        changedRounds.push({ next: r, before: current });
      }
    });

    var version = 'SITE-' + Utilities.formatDate(new Date(), APP.TZ, 'yyyyMMdd-HHmmss') + '-' + Utilities.getUuid().substring(0, 4).toUpperCase();
    preparedVersion = version;
    draft.version = version;
    draft.publishedAt = nowIso_();
    draft.publishedBy = 'ADMIN';
    var publishChanges = siteConfigChangeList_(previousPublished, draft);
    publishSummary = publishChanges.length ? publishChanges.map(function (x) { return x.label; }).slice(0, 12).join('; ') : 'Không có thay đổi nội dung';
    if (publishSummary.length > 450) publishSummary = publishSummary.substring(0, 447) + '...';

    // A PREPARED history row makes an interrupted publish visible for recovery.
    appendObject_('SiteConfigVersions', { version: version, config_json: JSON.stringify(draft), published_at: draft.publishedAt, published_by: 'ADMIN', summary: publishSummary, status: 'PREPARED', rollback_detail: '' });

    try {
      changedRounds.forEach(function (entry) {
        var r = entry.next;
        updateById_('Rounds', 'round_no', String(r.roundNo), { title: r.title, description: r.description, scheduled_at: r.scheduledAt, end_at: r.endAt, question_count: r.questionCount, duration_seconds: r.durationMinutes * 60, updated_at: nowIso_() });
      });
      setSetting_('SITE_CONFIG_PUBLISHED_JSON', JSON.stringify(draft));
      setSetting_('SITE_CONFIG_VERSION', version);
      updateById_('SiteConfigVersions', 'version', version, { status: 'PUBLISHED', rollback_detail: '' });
    } catch (publishError) {
      var rollbackErrors = [];
      changedRounds.slice().reverse().forEach(function (entry) {
        try {
          var old = entry.before;
          updateById_('Rounds', 'round_no', String(entry.next.roundNo), {
            title: old.title, description: old.description, scheduled_at: old.scheduled_at, end_at: old.end_at,
            question_count: old.question_count, duration_seconds: old.duration_seconds, updated_at: old.updated_at
          });
        } catch (rollbackRoundError) { rollbackErrors.push('Vong ' + entry.next.roundNo + ': ' + rollbackRoundError.message); }
      });
      try {
        if (previousPublishedRaw) setSetting_('SITE_CONFIG_PUBLISHED_JSON', previousPublishedRaw);
        if (previousVersion) setSetting_('SITE_CONFIG_VERSION', previousVersion);
      } catch (rollbackConfigError) { rollbackErrors.push('Cau hinh cong khai: ' + rollbackConfigError.message); }
      var rollbackStatus = rollbackErrors.length ? 'ROLLBACK_FAILED' : 'ROLLED_BACK';
      try { updateById_('SiteConfigVersions', 'version', version, { status: rollbackStatus, rollback_detail: rollbackErrors.join(' | ').substring(0, 900) || 'Da khoi phuc gia tri truoc khi xuat ban.' }); }
      catch (historyError) { rollbackErrors.push('Lich su: ' + historyError.message); }
      audit_('ADMIN', 'PUBLISH_SITE_CONFIG_ROLLBACK', 'SITE_CONFIG', version, 'Xuat ban that bai: ' + String(publishError.message || publishError) + '. Trang thai rollback: ' + rollbackStatus + '. ' + rollbackErrors.join(' | '));
      if (rollbackErrors.length) throw new Error('Xuat ban that bai va rollback co loi. KHONG tiep tuc mo vong thi; hay kiem tra bang Rounds, Settings va SiteConfigVersions. Chi tiet: ' + rollbackErrors.join(' | '));
      throw new Error('Xuat ban that bai. He thong da khoi phuc cau hinh va cac vong ve gia tri truoc do. Nguyen nhan: ' + String(publishError.message || publishError));
    }

    if (publishChanges.length) auditSiteConfigChanges_(previousPublished, draft, 'PUBLISH_SITE_CONFIG_FIELD');
    audit_('ADMIN', 'PUBLISH_SITE_CONFIG', 'SITE_CONFIG', version, 'Xuat ban cau hinh trung tam. Thay doi: ' + publishSummary);
    return { ok: true, version: version, publishedAt: draft.publishedAt, message: 'Da xuat ban cau hinh website.' };
  } finally { lock.releaseLock(); }
}

function assertSiteConfigVersionSchema_() {
  var sh = getSheet_('SiteConfigVersions');
  var lastColumn = Math.max(1, sh.getLastColumn());
  var headers = sh.getRange(1, 1, 1, lastColumn).getValues()[0].map(String);
  var required = ['version', 'config_json', 'published_at', 'published_by', 'summary', 'status', 'rollback_detail'];
  var missing = required.filter(function (h) { return headers.indexOf(h) < 0; });
  if (missing.length) throw new Error('Co so du lieu chua duoc nang cap V3.6.4. Thieu cot ' + missing.join(', ') + '. Hay sao luu va chay upgradeSystemV364() trong Apps Script editor truoc khi xuat ban.');
  return true;
}

function adminGetSiteConfigHistory(token, limit) {
  requireAdmin_(token);
  var max = Math.max(1, Math.min(100, Number(limit) || 30));
  return readRows_('SiteConfigVersions').sort(function (a, b) {
    return String(b.published_at || '').localeCompare(String(a.published_at || ''));
  }).slice(0, max).map(function (r) {
    var status = String(r.status || 'PUBLISHED'); // Legacy V3.6.0-V3.6.3 rows were published before the status column existed.
    return { version: String(r.version || ''), publishedAt: String(r.published_at || ''), publishedBy: String(r.published_by || ''), summary: String(r.summary || ''), status: status, canRestore: !!String(r.config_json || '') && status === 'PUBLISHED' };
  });
}

/** Restore one immutable published snapshot into the private draft only. It never changes the live/public config. */
function adminRestoreSiteConfigVersion(token, version) {
  requireAdmin_(token);
  version = cleanText_(version, 100);
  if (!version) throw new Error('Thieu ma phien ban cau hinh can khoi phuc.');
  var rows = readRows_('SiteConfigVersions');
  var row = rows.filter(function (r) { return String(r.version || '') === version; })[0];
  if (!row || !row.config_json || (String(row.status || 'PUBLISHED') !== 'PUBLISHED')) throw new Error('Khong tim thay snapshot da xuat ban hop le cua phien ban nay.');
  var snapshot;
  try { snapshot = JSON.parse(String(row.config_json)); } catch (e) { throw new Error('Snapshot cau hinh bi loi JSON, khong the khoi phuc.'); }
  validateSiteConfig_(snapshot);
  // Draft restore is private. Existing published config remains unchanged until a separate publish action.
  var currentDraft = getSiteConfigDraft_();
  snapshot.version = currentDraft.version || '';
  snapshot.publishedAt = currentDraft.publishedAt || '';
  snapshot.publishedBy = currentDraft.publishedBy || '';
  setSetting_('SITE_CONFIG_DRAFT_JSON', JSON.stringify(snapshot));
  var changes = siteConfigChangeList_(currentDraft, snapshot);
  audit_('ADMIN', 'RESTORE_SITE_CONFIG_DRAFT', 'SITE_CONFIG', version,
    'Khoi phuc snapshot ' + version + ' vao ban nhap; chua cong khai. So truong thay doi: ' + changes.length + '.');
  snapshot.logoDataUrl = getSiteAssetDataUrl_(snapshot.logoFileId);
  snapshot.heroImageDataUrl = getSiteAssetDataUrl_(snapshot.heroImageFileId);
  return { ok: true, version: version, changedFields: changes.map(function (x) { return x.label; }),
    message: 'Da dua ' + version + ' ve ban nhap. Cau hinh cong khai chua thay doi; hay xem truoc va xuat ban neu phu hop.', draft: snapshot };
}

function siteConfigChangeList_(before, after) {
  before = before || {}; after = after || {};
  var changes = [];
  function add(label, oldValue, newValue) {
    var a = oldValue == null ? '' : String(oldValue);
    var b = newValue == null ? '' : String(newValue);
    if (a !== b) changes.push({ label: label, oldValue: a, newValue: b });
  }
  [
    ['siteName', 'Tên website'], ['competitionTitle', 'Tên cuộc thi'],
    ['organizationName', 'Đơn vị tổ chức'], ['year', 'Năm tổ chức'],
    ['heroTitleLine1', 'Tiêu đề trang chủ dòng 1'], ['heroTitleLine2', 'Tiêu đề trang chủ dòng 2'],
    ['slogan', 'Khẩu hiệu'], ['heroDescription', 'Thông điệp trang chủ'],
    ['eventLabel', 'Nhãn sự kiện'], ['anniversaryText', 'Dòng kỷ niệm'], ['anniversaryEnabled', 'Hiển thị kỷ niệm'], ['anniversaryMode', 'Cách tính số năm'], ['anniversaryNumberManual', 'Số năm nhập tay'], ['anniversaryBaseYear', 'Năm gốc kỷ niệm'], ['anniversaryLabel', 'Nhãn số năm kỷ niệm'], ['anniversaryAuto', 'Tự tính số năm kỷ niệm'], ['eventLabelPrefix', 'Tiền tố sự kiện'], ['resultAnnouncementAt', 'Thời điểm công bố kết quả'], ['footerText', 'Thông điệp chân trang'],
    ['rulesPageTitle', 'Tiêu đề trang thể lệ'], ['rulesIntro', 'Giới thiệu thể lệ'], ['rulesAudience', 'Đối tượng dự thi'], ['rulesAttempt', 'Số lượt thi'],
    ['rulesGeneralText', 'Quy định chung'], ['rulesStepsText', 'Quy trình tham gia'], ['rulesScoringText', 'Cách tính điểm và xếp hạng'],
    ['rulesPredictionText', 'Quy định câu dự đoán'], ['rulesTimingText', 'Quy định thời gian'], ['rulesPublicationText', 'Công bố kết quả']
  ].forEach(function (pair) { add(pair[1], before[pair[0]], after[pair[0]]); });
  [['primary', 'chủ đạo'], ['secondary', 'phụ'], ['accent', 'nhấn'], ['background', 'nền']].forEach(function (pair) {
    add('Màu ' + pair[1], before.theme && before.theme[pair[0]], after.theme && after.theme[pair[0]]);
  });
  ['logoFileId', 'heroImageFileId'].forEach(function (key) {
    var a = String(before[key] || ''), b = String(after[key] || '');
    if (a !== b) {
      var label = key === 'logoFileId' ? 'Logo website' : 'Ảnh trang chủ';
      changes.push({ label: label, oldValue: a ? (b ? 'Đã có (ảnh cũ)' : 'Đã có ảnh') : 'Chưa có ảnh', newValue: b ? (a ? 'Đã thay ảnh' : 'Đã thêm ảnh') : 'Đã gỡ ảnh' });
    }
  });
  var beforeRounds = {}, afterRounds = {};
  (before.rounds || []).forEach(function (r) { beforeRounds[Number(r.roundNo)] = r; });
  (after.rounds || []).forEach(function (r) { afterRounds[Number(r.roundNo)] = r; });
  var roundKeys = Object.keys(beforeRounds).concat(Object.keys(afterRounds)).map(Number).filter(function (n, i, arr) { return arr.indexOf(n) === i; }).sort(function (a, b) { return a - b; });
  roundKeys.forEach(function (n) {
    var a = beforeRounds[n] || {}, b = afterRounds[n] || {};
    [['title', 'Tên vòng'], ['description', 'Mô tả vòng'], ['scheduledAt', 'Ngày giờ bắt đầu'], ['endAt', 'Ngày giờ kết thúc'], ['questionCount', 'Số câu kiến thức'], ['durationMinutes', 'Thời lượng làm bài tối đa (phút)']].forEach(function (pair) {
      add('Vòng ' + n + ' – ' + pair[1], a[pair[0]], b[pair[0]]);
    });
  });
  return changes;
}
function auditSiteConfigChanges_(before, after, action) {
  var changes = siteConfigChangeList_(before, after);
  changes.forEach(function (c) {
    var oldText = String(c.oldValue || '(trống)').substring(0, 360);
    var newText = String(c.newValue || '(trống)').substring(0, 360);
    audit_('ADMIN', action, 'SITE_CONFIG_FIELD', c.label, 'Giá trị cũ: ' + oldText + ' | Giá trị mới: ' + newText);
  });
  return changes.length;
}

function applyAnniversaryFields_(config) {
  // V3.9.7 compatibility shim: anniversary/event text is manual-only.
  // This helper intentionally never calculates from a base year or prefix.
  config = config || {};
  var manualNumber = Number(config.anniversaryNumberManual !== undefined ? config.anniversaryNumberManual : (config.anniversaryNumber || 0));
  if (!isFinite(manualNumber) || Math.floor(manualNumber) !== manualNumber || manualNumber < 0 || manualNumber > 999) {
    throw new Error('Số năm kỷ niệm nhập tay phải từ 0 đến 999.');
  }
  config.anniversaryMode = 'MANUAL';
  config.anniversaryAuto = false;
  config.anniversaryBaseYear = 0;
  config.eventLabelPrefix = '';
  config.anniversaryNumberManual = manualNumber;
  config.anniversaryNumber = manualNumber;
  config.anniversaryLabel = cleanText_(config.anniversaryLabel || 'NĂM TUỔI TRẺ', 60);
  config.eventLabel = cleanText_(config.eventLabel || '', 140);
  config.anniversaryText = cleanText_(config.anniversaryText || '', 160);
  config.anniversaryEnabled = manualNumber > 0 || !!config.anniversaryText;
  return config;
}

function defaultSiteConfig_() {
  return {
    siteName: 'BA LĂNG YOUTH ARENA 2027',
    competitionTitle: 'TỰ HÀO TUỔI TRẺ BA LĂNG',
    heroTitleLine1: 'TỰ HÀO',
    heroTitleLine2: 'TUỔI TRẺ BA LĂNG',
    organizationName: 'CHI ĐOÀN THÔN BA LĂNG',
    slogan: 'BẢN LĨNH – TRI THỨC – KHÁT VỌNG TUỔI TRẺ',
    heroDescription: 'Hành trình chinh phục tri thức, bản lĩnh và khát vọng cống hiến qua các vòng thi trực tuyến của cuộc thi.',
    eventLabel: 'THÁNG THANH NIÊN 2027 · KỶ NIỆM 96 NĂM',
    anniversaryText: '26/3/1931 – 26/3/2027 · ĐOÀN TNCS HỒ CHÍ MINH',
    eventLabelPrefix: '', anniversaryEnabled: true, anniversaryMode: 'MANUAL', anniversaryNumberManual: 96, anniversaryNumber: 96, anniversaryBaseYear: 0, anniversaryLabel: 'NĂM TUỔI TRẺ', anniversaryAuto: false,
    resultAnnouncementAt: '2027-03-26T18:00:00+07:00',
    footerText: 'HỆ THỐNG CUỘC THI TRỰC TUYẾN',
    rulesPageTitle: 'Thể lệ & hướng dẫn dự thi',
    rulesIntro: 'Thông tin để thí sinh nắm rõ quy trình tham gia các vòng thi trực tuyến của cuộc thi.',
    rulesAudience: 'Mọi cá nhân và đơn vị đều có thể dự thi; chỉ Chi đoàn thôn Ba Lăng được xếp hạng nhận giải',
    rulesAttempt: '01 lượt thi chính thức/vòng',
    rulesGeneralText: 'Mọi cá nhân và đơn vị đều có thể tự tạo tài khoản, xác thực số điện thoại và tham gia các vòng thi. Chỉ thí sinh được Ban Tổ chức xác minh thuộc Chi đoàn thôn Ba Lăng mới được tính vào bảng xếp hạng chính thức và xét giải.',
    rulesStepsText: 'Nhập họ tên, ngày sinh, đơn vị tham gia và số điện thoại.\nTự tạo mật khẩu; tên đăng nhập mặc định là số điện thoại.\nXác thực số điện thoại bằng mã OTP SMS để kích hoạt tài khoản.\nĐăng nhập bằng số điện thoại và mật khẩu để tham gia vòng thi đang mở.\nSau câu kiến thức cuối cùng, trả lời câu dự đoán số thí sinh đạt điểm tuyệt đối.\nKiểm tra và nộp bài; hệ thống chấm điểm sau khi nhận cả đáp án và dự đoán.\nTheo dõi kết quả cá nhân; bảng xếp hạng nhận giải chỉ gồm thí sinh Chi đoàn thôn Ba Lăng đã được BTC xác minh.',
    rulesScoringText: 'Mỗi vòng có tối đa 100 điểm. Điểm mỗi câu được tính tự động theo số câu đã cấu hình; câu sai hoặc bỏ trống được 0 điểm. Tổng điểm là tổng điểm của tất cả vòng thi được cấu hình cho cuộc thi; vòng không tham gia được tính 0 điểm. Nếu bằng tổng điểm, ưu tiên điểm vòng cuối cùng cao hơn, số câu vận dụng đúng cộng dồn cao hơn, sau đó là tổng thời gian làm bài thực tế ngắn hơn. Nếu vẫn bằng nhau, các thí sinh đồng hạng.',
    rulesPredictionText: 'Sau khi trả lời đủ tất cả câu kiến thức, hệ thống mới mở câu dự đoán tiếp theo (ví dụ câu 11 khi có 10 câu kiến thức, câu 21 khi có 20 câu). Thí sinh nhập số người dự đoán sẽ trả lời đúng toàn bộ câu kiến thức. Câu dự đoán bắt buộc trước khi nộp bài thủ công, không tính điểm và không ảnh hưởng thứ hạng. Nếu hết giờ, hệ thống tự nộp bài theo quy chế và có thể ghi nhận lượt đó không có dự đoán.',
    rulesTimingText: 'Thí sinh chỉ được bắt đầu lượt thi trong khung giờ mở vòng và khi còn đủ thời lượng làm bài tối đa trước giờ kết thúc. Đồng hồ được tính theo máy chủ. Thời gian hiển thị ở bảng kết quả là thời gian làm bài thực tế, tính từ lúc máy chủ bắt đầu lượt thi đến khi máy chủ nhận bài nộp, không phải thời lượng tối đa được cấp.',
    rulesPublicationText: 'Điểm cá nhân hiển thị sau khi nộp bài. Bảng thành tích chung từng vòng và bảng tổng ghi nhận thí sinh có bài thi hợp lệ từ tất cả chi đoàn, trường học, cơ quan, đơn vị và thí sinh tự do. Bảng xét giải riêng chỉ gồm thí sinh thuộc Chi đoàn thôn Ba Lăng đã được Ban Tổ chức xác minh. Bảng xếp hạng công khai sau khi Ban Tổ chức kiểm tra và công bố.',
    year: 2027,
    theme: { primary: '#2878D4', secondary: '#159D9A', accent: '#DFA629', background: '#F4F8FE' },
    logoFileId: '', heroImageFileId: '', rounds: []
  };
}

function getSiteConfigDraft_() {
  var raw = getSetting_('SITE_CONFIG_DRAFT_JSON');
  var base = defaultSiteConfig_();
  if (raw) { try { base = Object.assign(base, JSON.parse(raw)); } catch (e) {} }
  if (base.anniversaryBaseYear === undefined) base.anniversaryBaseYear = 0;
  if (base.anniversaryLabel === undefined) base.anniversaryLabel = 'NĂM TUỔI TRẺ';
  if (base.anniversaryEnabled === undefined) base.anniversaryEnabled = true;
  base.anniversaryMode = 'MANUAL';
  if (base.anniversaryNumberManual === undefined) base.anniversaryNumberManual = Math.max(0, Number(base.anniversaryNumber || 0));
  base.anniversaryAuto = false; base.anniversaryBaseYear = 0; base.eventLabelPrefix = ''; base.anniversaryNumber = Number(base.anniversaryNumberManual || 0); base.anniversaryEnabled = Number(base.anniversaryNumberManual || 0) > 0 || !!String(base.anniversaryText || '').trim();
  if (base.resultAnnouncementAt === undefined) base.resultAnnouncementAt = String(base.year || 2027) + '-03-26T18:00:00+07:00';
  if (!Array.isArray(base.rounds) || !base.rounds.length || base.rounds.length > 12) base.rounds = buildSiteRoundConfig_();
  return base;
}
function getPublishedSiteConfig_() {
  var raw = getSetting_('SITE_CONFIG_PUBLISHED_JSON');
  var base = defaultSiteConfig_();
  if (raw) { try { base = Object.assign(base, JSON.parse(raw)); } catch (e) {} }
  if (base.anniversaryBaseYear === undefined) base.anniversaryBaseYear = 0;
  if (base.anniversaryLabel === undefined) base.anniversaryLabel = 'NĂM TUỔI TRẺ';
  if (base.anniversaryEnabled === undefined) base.anniversaryEnabled = true;
  base.anniversaryMode = 'MANUAL';
  if (base.anniversaryNumberManual === undefined) base.anniversaryNumberManual = Math.max(0, Number(base.anniversaryNumber || 0));
  base.anniversaryAuto = false; base.anniversaryBaseYear = 0; base.eventLabelPrefix = ''; base.anniversaryNumber = Number(base.anniversaryNumberManual || 0); base.anniversaryEnabled = Number(base.anniversaryNumberManual || 0) > 0 || !!String(base.anniversaryText || '').trim();
  if (base.resultAnnouncementAt === undefined) base.resultAnnouncementAt = String(base.year || 2027) + '-03-26T18:00:00+07:00';
  if (!Array.isArray(base.rounds) || !base.rounds.length || base.rounds.length > 12) base.rounds = buildSiteRoundConfig_();
  return base;
}
function buildSiteRoundConfig_() {
  return readRows_('Rounds').map(function (r) { return { roundNo: Number(r.round_no), title: String(r.title || ''), description: String(r.description || ''), scheduledAt: String(r.scheduled_at || ''), endAt: String(r.end_at || ''), questionCount: getRoundQuestionCount_(r), durationMinutes: Math.max(5, Math.round(Number(r.duration_seconds || 720) / 60)) }; });
}
function normalizeSiteRoundDrafts_(rounds) {
  if (!Array.isArray(rounds) || rounds.length < 1 || rounds.length > 12) throw new Error('Cấu hình phải có từ 1 đến 12 vòng thi.');
  return rounds.map(function (r, i) {
    var roundNo = Number(r.roundNo);
    var title = cleanText_(r.title, 120);
    var description = cleanText_(r.description, 600);
    var scheduledAt = normalizeScheduledAt_(r.scheduledAt);
    var endAt = normalizeScheduledAt_(r.endAt);
    if (new Date(endAt).getTime() <= new Date(scheduledAt).getTime()) throw new Error('Ngay gio ket thuc Vong ' + roundNo + ' phai sau ngay gio bat dau.');
    var questionCount = Number(r.questionCount);
    var durationMinutes = Number(r.durationMinutes);
    if (roundNo !== i + 1 || !title || !description) throw new Error('Thong tin Vong ' + (i + 1) + ' chua hop le.');
    if (!Number.isInteger(questionCount) || questionCount < APP.MIN_QUESTIONS_PER_ROUND || questionCount > APP.MAX_QUESTIONS_PER_ROUND) throw new Error('So cau Vong ' + roundNo + ' phai tu 5 den 50.');
    if (!Number.isInteger(durationMinutes) || durationMinutes < 5 || durationMinutes > 120) throw new Error('Thoi gian Vong ' + roundNo + ' phai tu 5 den 120 phut.');
    return { roundNo: roundNo, title: title, description: description, scheduledAt: scheduledAt, endAt: endAt, questionCount: questionCount, durationMinutes: durationMinutes };
  });
}
function normalizeScheduledAt_(value) {
  var s = String(value || '').trim();
  if (/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$/.test(s)) s += ':00+07:00';
  if (!/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(?:\+07:00|Z)$/.test(s) || isNaN(new Date(s).getTime())) throw new Error('Ngay gio vong thi khong hop le.');
  return s;
}
function validateSiteConfig_(c) {
  ['siteName','competitionTitle','heroTitleLine1','heroTitleLine2','organizationName','slogan','heroDescription','eventLabel','footerText','rulesPageTitle','rulesIntro','rulesAudience','rulesAttempt','rulesGeneralText','rulesStepsText','rulesScoringText','rulesPredictionText','rulesTimingText','rulesPublicationText'].forEach(function (k) { if (!String(c[k] || '').trim()) throw new Error('Thieu truong cau hinh: ' + k); });
  if (String(c.anniversaryText || '').length > 160) throw new Error('Dòng kỷ niệm không được vượt quá 160 ký tự.');
  if (!Number.isInteger(Number(c.anniversaryNumberManual || 0)) || Number(c.anniversaryNumberManual || 0) < 0 || Number(c.anniversaryNumberManual || 0) > 999) throw new Error('Số năm kỷ niệm nhập tay phải từ 0 đến 999.');
  if (!Number.isInteger(Number(c.year)) || Number(c.year) < 2020 || Number(c.year) > 2100) throw new Error('Nam to chuc khong hop le.');
  if (c.resultAnnouncementAt && isNaN(new Date(c.resultAnnouncementAt).getTime())) throw new Error('Thời điểm công bố kết quả không hợp lệ.');
  if (!c.theme || !/^#[0-9A-Fa-f]{6}$/.test(c.theme.primary) || !/^#[0-9A-Fa-f]{6}$/.test(c.theme.secondary) || !/^#[0-9A-Fa-f]{6}$/.test(c.theme.accent) || !/^#[0-9A-Fa-f]{6}$/.test(c.theme.background)) throw new Error('Mau sac phai la ma HEX hop le.');
  var bgHex = c.theme.background.replace('#', ''), bgRgb = [0, 2, 4].map(function (i) { return parseInt(bgHex.substring(i, i + 2), 16) / 255; });
  var bgLinear = bgRgb.map(function (v) { return v <= 0.04045 ? v / 12.92 : Math.pow((v + 0.055) / 1.055, 2.4); });
  var bgLuminance = 0.2126 * bgLinear[0] + 0.7152 * bgLinear[1] + 0.0722 * bgLinear[2];
  if (bgLuminance < 0.72) throw new Error('Mau nen phai du sang (do sang tuong doi toi thieu 0.72) de bao dam do tuong phan va kha nang doc.');
  if (!Array.isArray(c.rounds) || c.rounds.length < 1 || c.rounds.length > 12) throw new Error('Cần có từ 1 đến 12 vòng thi.');
  c.rounds.forEach(function (r, i) { if (Number(r.roundNo) !== i + 1) throw new Error('Danh sách vòng thi phải liên tục từ Vòng 1, không được bỏ số thứ tự.'); });
}
/** Upload a private image through Drive API files.create using the narrow drive.file OAuth scope. */
function driveApiCreatePrivateImageFile_(blob) {
  var boundary = 'BLYA_' + Utilities.getUuid().replace(/-/g, '');
  var metadata = { name: blob.getName(), mimeType: blob.getContentType() };
  var head = '--' + boundary + '\r\nContent-Type: application/json; charset=UTF-8\r\n\r\n' + JSON.stringify(metadata) + '\r\n--' + boundary + '\r\nContent-Type: ' + blob.getContentType() + '\r\n\r\n';
  var tail = '\r\n--' + boundary + '--';
  var payload = Utilities.newBlob(head, 'text/plain').getBytes().concat(blob.getBytes()).concat(Utilities.newBlob(tail, 'text/plain').getBytes());
  var response = UrlFetchApp.fetch('https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart&fields=id,name,mimeType', {
    method: 'post', contentType: 'multipart/related; boundary=' + boundary, payload: payload,
    headers: { Authorization: 'Bearer ' + ScriptApp.getOAuthToken() }, muteHttpExceptions: true
  });
  var code = response.getResponseCode();
  if (code < 200 || code >= 300) throw new Error('Không tải được ảnh lên Drive (HTTP ' + code + '): ' + String(response.getContentText() || '').substring(0, 300));
  var result = JSON.parse(response.getContentText() || '{}');
  if (!result.id) throw new Error('Drive API không trả về mã tệp ảnh.');
  return String(result.id);
}
function getSiteAssetDataUrl_(fileId) {
  if (!fileId) return '';
  try {
    var response = UrlFetchApp.fetch('https://www.googleapis.com/drive/v3/files/' + encodeURIComponent(String(fileId)) + '?alt=media', {
      method: 'get', headers: { Authorization: 'Bearer ' + ScriptApp.getOAuthToken() }, muteHttpExceptions: true
    });
    var code = response.getResponseCode();
    if (code < 200 || code >= 300) throw new Error('Drive API trả về HTTP ' + code + '.');
    var headers = response.getAllHeaders ? response.getAllHeaders() : response.getHeaders();
    var mime = String(headers['Content-Type'] || headers['content-type'] || '').split(';')[0].trim().toLowerCase();
    if (!/^image\/(png|jpeg|webp)$/.test(mime)) return '';
    var bytes = response.getContent();
    var limit = 900 * 1024;
    if (!bytes || bytes.length > limit) return '';
    return 'data:' + mime + ';base64,' + Utilities.base64Encode(bytes);
  } catch (e) { console.warn('Cannot read private site asset: ' + e.message); return ''; }
}
function normalizeHexColor_(value, fallback) { var s = String(value || '').trim(); return /^#[0-9A-Fa-f]{6}$/.test(s) ? s.toUpperCase() : fallback; }

/** Ban To chuc doc cau hinh/thong bao du thao. */
function adminGetPrivacySettings(token) {
  requireAdmin_(token);
  return { config: getPrivacyConfig_(), published: getSetting_('PRIVACY_NOTICE_PUBLISHED') === 'true', version: getSetting_('PRIVACY_NOTICE_VERSION') || '', notice: getPublishedPrivacyNotice_() };
}

/** Luu du thao chinh sach; thao tac nay dong dang ky cho den khi thong bao moi duoc xuat ban. */
function adminSavePrivacyDraft(token, form) {
  requireAdmin_(token);
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    if (readRows_('Attempts').some(function (a) { return a.status === 'IN_PROGRESS'; })) throw new Error('Khong the sua thong bao quyen rieng tu khi dang co luot thi dang dien ra. Hay dong/ket thuc vong thi truoc.');
    form = form || {};
    var config = {
      controllerName: cleanText_(form.controllerName, 160),
      contactName: cleanText_(form.contactName, 120),
      contactPhone: normalizePhone_(form.contactPhone),
      contactEmail: cleanText_(form.contactEmail, 160),
      purpose: cleanText_(form.purpose, 1200),
      accessScope: cleanText_(form.accessScope, 1200),
      storageInfo: cleanText_(form.storageInfo, 600),
      contactRetentionDays: Number(form.contactRetentionDays),
      resultRetentionDays: Number(form.resultRetentionDays),
      eventEndDate: String(form.eventEndDate || '').trim()
    };
    if (!config.controllerName || !config.contactName) throw new Error('Can dien ten don vi chiu trach nhiem va nguoi dau moi lien he.');
    if (!/^\+?[0-9]{9,15}$/.test(config.contactPhone)) throw new Error('So dien thoai dau moi phai hop le.');
    if (config.contactEmail && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(config.contactEmail)) throw new Error('Email lien he khong hop le.');
    if (!config.purpose || !config.accessScope || !config.storageInfo) throw new Error('Can mo ta muc dich, pham vi truy cap va noi luu tru du lieu.');
    if (!Number.isInteger(config.contactRetentionDays) || config.contactRetentionDays < 1 || config.contactRetentionDays > 1095) throw new Error('Thoi han luu ngay sinh/so dien thoai phai tu 1 den 1095 ngay sau ngay ket thuc su kien.');
    if (!Number.isInteger(config.resultRetentionDays) || config.resultRetentionDays < config.contactRetentionDays || config.resultRetentionDays > 1825) throw new Error('Thoi han luu ten va ket qua phai lon hon hoac bang thoi han luu thong tin lien he, toi da 1825 ngay.');
    if (!isIsoDate_(config.eventEndDate)) throw new Error('Ngay ket thuc su kien khong hop le.');
    config.savedAt = nowIso_();
    setSetting_('PRIVACY_CONFIG_JSON', JSON.stringify(config));
    setSetting_('PRIVACY_NOTICE_PUBLISHED', 'false');
    setSetting_('REGISTRATION_ENABLED', 'false');
    audit_('ADMIN', 'SAVE_PRIVACY_DRAFT', 'PRIVACY', 'DRAFT', 'Luu du thao thong bao; tam dung tiep nhan dang ky cho den khi xuat ban.');
    return { ok: true, config: config, published: false, message: 'Da luu du thao. Hay xem lai va xuat ban thong bao truoc khi mo dang ky.' };
  } finally { lock.releaseLock(); }
}

/** Xuat ban phien ban thong bao bat bien va mo dang ky sau xac nhan cua Ban To chuc. */
function adminPublishPrivacyNotice(token, confirmPublish) {
  requireAdmin_(token);
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    if (readRows_('Attempts').some(function (a) { return a.status === 'IN_PROGRESS'; })) throw new Error('Khong the xuat ban thong bao moi khi con luot thi dang dien ra.');
    if (confirmPublish !== true) throw new Error('Ban can xac nhan da kiem tra noi dung thong bao va thoi han luu tru.');
    var config = getPrivacyConfig_();
    if (!config.controllerName || !config.contactName || !config.contactPhone || !config.purpose || !config.accessScope || !config.storageInfo || !isIsoDate_(config.eventEndDate)) throw new Error('Thong bao chua du thong tin bat buoc.');
    if (!/twilio/i.test(String(config.accessScope || ''))) throw new Error('Phạm vi truy cập cần nêu rõ Twilio Verify là nhà cung cấp dịch vụ OTP SMS trước khi công bố thông báo quyền riêng tư.');
    if (!getPhoneVerificationProviderStatus().configured) throw new Error('Chưa cấu hình OTP SMS. Hãy thiết lập TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN và TWILIO_VERIFY_SERVICE_SID trong Script Properties trước khi mở đăng ký.');
    if (!Number.isInteger(Number(config.contactRetentionDays)) || !Number.isInteger(Number(config.resultRetentionDays)) || Number(config.contactRetentionDays) < 1 || Number(config.resultRetentionDays) < Number(config.contactRetentionDays) || Number(config.resultRetentionDays) > 1825) throw new Error('Thoi han luu tru chua hop le.');
    var count = readRows_('PrivacyNotices').length + 1;
    var contestTag = String(activeCompetitionId_() || 'DEFAULT').replace(/[^A-Za-z0-9]/g, '').toUpperCase().slice(-10) || 'DEFAULT';
    var version = 'BL-' + contestTag + '-PRIVACY-' + String(new Date().getFullYear()) + '-' + String(count).padStart(3, '0');
    var publishedAt = nowIso_();
    var immutable = JSON.parse(JSON.stringify(config));
    immutable.noticeVersion = version;
    immutable.publishedAt = publishedAt;
    appendObject_('PrivacyNotices', { notice_version: version, notice_json: JSON.stringify(immutable), published_at: publishedAt, created_by: 'ADMIN', status: 'PUBLISHED' });
    setSetting_('PRIVACY_NOTICE_VERSION', version);
    setSetting_('PRIVACY_NOTICE_PUBLISHED', 'true');
    setSetting_('REGISTRATION_ENABLED', 'true');
    audit_('ADMIN', 'PUBLISH_PRIVACY_NOTICE', 'PRIVACY', version, 'Xuat ban thong bao quyen rieng tu; mo dang ky.');
    return { ok: true, version: version, publishedAt: publishedAt, registrationEnabled: true };
  } finally { lock.releaseLock(); }
}

/** Bước 1: tiếp nhận đăng ký mở cho mọi cá nhân/đơn vị; tư cách xếp hạng được xác minh riêng. */
function registerParticipant(form) {
  assertInitialized_();
  form = form || {};
  var fullName = normalizeName_(form.fullName);
  var dob = String(form.dob || '').trim();
  var unit = cleanText_(form.unit || '', 120);
  var phone = normalizePhone_(form.phone);
  if (!fullName || fullName.length > APP.MAX_NAME) throw new Error('Vui lòng nhập họ tên hợp lệ.');
  if (!isIsoDate_(dob)) throw new Error('Ngày sinh không hợp lệ.');
  if (!unit || unit.length < 2) throw new Error('Vui lòng nhập đơn vị Đoàn hoặc đơn vị tham gia.');
  if (!/^\+?[0-9]{9,15}$/.test(phone)) throw new Error('Số điện thoại không hợp lệ.');
  var notice = getPublishedPrivacyNotice_();
  if (!notice || !registrationWindowState_().open) throw new Error(registrationWindowState_().message || 'Ban Tổ chức chưa mở đăng ký.');
  if (form.privacyAccepted !== true || String(form.privacyNoticeVersion || '') !== String(notice.noticeVersion)) throw new Error('Vui lòng đọc và đồng ý với thông báo quyền riêng tư hiện hành.');

  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    var rows = readRows_('Participants');
    var samePhone = rows.filter(function (p) { return phoneComparable_(p.phone) === phoneComparable_(phone); });
    if (samePhone.length > 1) throw new Error('Số điện thoại đang gắn với nhiều hồ sơ. Vui lòng liên hệ Ban Tổ chức để đối chiếu.');
    var participant = samePhone[0] || null;

    if (participant) {
      if (normalizeSearch_(participant.full_name) !== normalizeSearch_(fullName) || String(participant.dob) !== dob) {
        throw new Error('Số điện thoại này đã gắn với hồ sơ khác. Vui lòng kiểm tra lại thông tin hoặc liên hệ Ban Tổ chức.');
      }
      if (participant.status === 'REJECTED' || participant.status === 'SUSPENDED') {
        throw new Error('Tài khoản/hồ sơ đang bị từ chối hoặc tạm khóa. Vui lòng liên hệ Ban Tổ chức.');
      }
      // Không thay đổi dữ liệu hồ sơ đã có tài khoản/xác thực nếu người dùng gọi lại form đăng ký.
      if (String(participant.account_status || '') === 'ACTIVE') throw new Error('Tài khoản đã được tạo. Vui lòng đăng nhập bằng số điện thoại và mật khẩu.');
      if (participant.phone_verified_at && String(participant.phone_verified_at).trim()) throw new Error('Số điện thoại này đã được xác thực. Vui lòng đăng nhập hoặc sử dụng chức năng quên mật khẩu.');
      if (String(participant.unit || '') !== unit) {
        // Cho phép người tham gia tự khai lại đơn vị khi chưa kích hoạt tài khoản;
        // nếu thay đổi đơn vị thì phải xác minh lại tư cách nhận giải.
        updateById_('Participants', 'participant_id', participant.participant_id, {
          unit: unit,
          award_eligible: 'FALSE',
          award_eligibility_reason: 'Thí sinh đã khai báo thay đổi đơn vị; cần BTC xác minh lại tư cách xếp hạng/nhận giải.'
        });
        participant = findById_('Participants', 'participant_id', participant.participant_id);
      }

      // Hồ sơ cũ đã được BTC duyệt tại Ba Lăng tiếp tục đủ điều kiện. Hồ sơ PENDING
      // được phép tham gia nhưng không tự động được đưa vào danh sách xét giải.
      if (participant.status !== 'APPROVED') {
        // Mở quyền dự thi, nhưng không tự cấp tư cách xếp hạng/nhận giải.
        updateById_('Participants', 'participant_id', participant.participant_id, {
          status: 'APPROVED', approved_at: nowIso_(),
          award_eligible: 'FALSE',
          award_eligibility_reason: 'Được mở quyền dự thi khi đăng ký; BTC cần xác minh riêng tư cách nhận giải.'
        });
        participant = findById_('Participants', 'participant_id', participant.participant_id);
      }
    } else {
      // Không còn bắt buộc phải có tên trong danh sách BTC mới được tạo tài khoản.
      // Danh sách BTC chỉ còn dùng để xác minh tư cách xếp hạng/nhận giải.
      // Không chặn đăng ký chỉ vì tên/ngày sinh trùng hồ sơ BTC nhưng dùng số điện thoại khác.
      // Tư cách nhận giải của hồ sơ tự đăng ký vẫn mặc định FALSE và phải được BTC xác minh riêng.
      var id = 'BL27-' + Utilities.getUuid().replace(/-/g, '').substring(0, 10).toUpperCase();
      var now = nowIso_();
      appendObject_('Participants', {
        participant_id: id, full_name: fullName, dob: dob, unit: unit, phone: phone,
        status: 'APPROVED', privacy_consent_at: '', privacy_notice_version: '', session_version: 1,
        code_salt: '', code_hash: '', created_at: now, approved_at: now, last_login_at: '', notes: 'Tự đăng ký tham gia cuộc thi. Được dự thi sau khi xác thực số điện thoại; chưa đủ tư cách xếp hạng/nhận giải cho đến khi BTC xác minh thuộc Chi đoàn thôn Ba Lăng.',
        contact_data_purged_at: '', identity_data_anonymized_at: '', username: phone, password_salt: '', password_hash: '',
        account_status: 'NOT_CREATED', phone_verified_at: '', otp_requested_at: '', account_created_at: '', password_reset_requested_at: '', registration_ticket_hash: '', account_migration_v376_at: '',
        award_eligible: 'FALSE', award_eligibility_reason: 'Tự đăng ký; chưa được BTC xác minh thuộc Chi đoàn thôn Ba Lăng.', award_verified_at: '', registration_source: 'SELF'
      });
      participant = findById_('Participants', 'participant_id', id);
    }

    phone = normalizePhone_(participant.phone);
    var ticket = Utilities.getUuid().replace(/-/g, '') + Utilities.getUuid().replace(/-/g, '');
    var payload = { participantId: participant.participant_id, phone: phone, noticeVersion: notice.noticeVersion, issuedAt: Date.now() };
    CacheService.getScriptCache().put('REG_SETUP:' + secretHash_(ticket, 'reg-setup'), JSON.stringify(payload), 600);
    var consentAt = nowIso_();
    updateById_('Participants', 'participant_id', participant.participant_id, {
      privacy_consent_at: consentAt, privacy_notice_version: notice.noticeVersion,
      registration_ticket_hash: secretHash_(ticket, 'reg-setup')
    });
    recordParticipantConsent_(participant.participant_id, notice.noticeVersion, 'SELF_REGISTRATION', consentAt);
    var eligible = participantIsAwardEligible_(participant);
    audit_('PUBLIC', 'REGISTRATION_IDENTITY_ACCEPTED', 'PARTICIPANT', participant.participant_id,
      'Tiếp nhận đăng ký tự do; ' + (eligible ? 'đã có tư cách xét giải do BTC xác minh thuộc Chi đoàn thôn Ba Lăng' : 'chỉ có quyền dự thi, chưa có tư cách xếp hạng/nhận giải') + '; ghi nhận đồng ý thông báo quyền riêng tư ' + notice.noticeVersion + '.');
    return {
      ok: true, registrationTicket: ticket, phone: phone, maskedPhone: maskPhone_(phone),
      awardEligible: eligible,
      message: 'Thông tin hợp lệ. Tiếp tục thiết lập mật khẩu tài khoản.'
    };
  } finally { lock.releaseLock(); }
}

/** Bước 2: tạo thông tin tài khoản và gửi OTP tự động qua SMS provider. */
function createParticipantAccount(registrationTicket, password, confirmPassword) {
  assertInitialized_();
  var ticket = String(registrationTicket || '').trim();
  var payload = getRegistrationTicket_(ticket);
  validateParticipantPassword_(password);
  if (String(password || '') !== String(confirmPassword || '')) throw new Error('Mật khẩu nhập lại chưa trùng khớp.');
  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    var p = findById_('Participants', 'participant_id', payload.participantId);
    if (!p || p.status !== 'APPROVED' || phoneComparable_(p.phone) !== phoneComparable_(payload.phone) || String(p.registration_ticket_hash || '') !== secretHash_(ticket, 'reg-setup')) throw new Error('Hồ sơ hoặc phiên đăng ký không còn hợp lệ. Vui lòng thực hiện lại bước thông tin cá nhân.');
    var notice = getPublishedPrivacyNotice_();
    if (!notice || String(notice.noticeVersion) !== String(payload.noticeVersion) || String(p.privacy_notice_version || '') !== String(notice.noticeVersion)) throw new Error('Thông báo quyền riêng tư đã thay đổi. Vui lòng thực hiện lại bước đăng ký.');
    if (String(p.account_status || '') === 'ACTIVE') throw new Error('Tài khoản đã được tạo. Vui lòng đăng nhập.');
    if (!getPhoneVerificationProviderStatus().configured) throw new Error('Chưa cấu hình dịch vụ xác thực số điện thoại. Ban Tổ chức cần thiết lập nhà cung cấp OTP SMS trước khi mở đăng ký.');
    twilioSendVerification_(payload.phone);
    var salt = Utilities.getUuid().replace(/-/g, '');
    updateById_('Participants', 'participant_id', p.participant_id, {
      username: payload.phone,
      password_salt: salt,
      password_hash: hashParticipantPassword_(password, salt),
      account_status: 'PENDING_PHONE',
      otp_requested_at: nowIso_(),
      password_reset_requested_at: '',
      code_salt: '', code_hash: ''
    });
    audit_('PUBLIC', 'PARTICIPANT_ACCOUNT_SETUP_STARTED', 'PARTICIPANT', p.participant_id, 'Đã tạo thông tin tài khoản chờ xác thực số điện thoại; OTP gửi qua SMS provider.');
    return { ok: true, otpSent: true, maskedPhone: maskPhone_(payload.phone), expiresInSeconds: 600, provider: 'SMS' };
  } finally { lock.releaseLock(); }
}

/** Bước 3: kiểm tra OTP SMS, kích hoạt tài khoản và tự đăng nhập. */
function verifyParticipantPhone(registrationTicket, otpCode) {
  assertInitialized_();
  var ticket = String(registrationTicket || '').trim();
  var payload = getRegistrationTicket_(ticket);
  var code = String(otpCode || '').replace(/\s/g, '');
  if (!/^\d{4,10}$/.test(code)) throw new Error('Mã xác thực không hợp lệ.');

  // Validate the active ticket and pending account before making the provider call.
  var before = findById_('Participants', 'participant_id', payload.participantId);
  if (!before || before.status !== 'APPROVED' || phoneComparable_(before.phone) !== phoneComparable_(payload.phone) ||
      String(before.account_status || '') !== 'PENDING_PHONE' ||
      String(before.registration_ticket_hash || '') !== secretHash_(ticket, 'reg-setup')) {
    throw new Error('Hồ sơ tạo tài khoản không còn hợp lệ. Vui lòng thực hiện lại đăng ký.');
  }
  var notice = getPublishedPrivacyNotice_();
  if (!notice || String(notice.noticeVersion) !== String(payload.noticeVersion) || String(before.privacy_notice_version || '') !== String(notice.noticeVersion)) {
    throw new Error('Thông báo quyền riêng tư đã thay đổi. Vui lòng thực hiện lại bước xác nhận.');
  }
  var approved = twilioCheckVerification_(payload.phone, code);
  if (!approved) throw new Error('Mã xác thực không chính xác hoặc đã hết hạn. Vui lòng kiểm tra SMS và thử lại.');

  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    var p = findById_('Participants', 'participant_id', payload.participantId);
    var currentNotice = getPublishedPrivacyNotice_();
    if (!p || p.status !== 'APPROVED' || phoneComparable_(p.phone) !== phoneComparable_(payload.phone) ||
        String(p.account_status || '') !== 'PENDING_PHONE' ||
        String(p.registration_ticket_hash || '') !== secretHash_(ticket, 'reg-setup')) {
      throw new Error('Phiên đăng ký đã được thay thế hoặc không còn hợp lệ. Vui lòng thực hiện lại.');
    }
    if (!currentNotice || String(currentNotice.noticeVersion) !== String(payload.noticeVersion) || String(p.privacy_notice_version || '') !== String(currentNotice.noticeVersion)) {
      throw new Error('Thông báo quyền riêng tư đã thay đổi. Vui lòng thực hiện lại bước xác nhận.');
    }

    // Activate first, then create the session so all session checks see an ACTIVE, verified account.
    updateById_('Participants', 'participant_id', p.participant_id, {
      username: payload.phone, account_status: 'ACTIVE', phone_verified_at: nowIso_(),
      account_created_at: p.account_created_at || nowIso_(), otp_requested_at: '',
      password_reset_requested_at: '', registration_ticket_hash: ''
    });
    p = findById_('Participants', 'participant_id', p.participant_id);
    var login = completeParticipantLoginLocked_(p, 'PHONE_VERIFIED_REGISTRATION');
    CacheService.getScriptCache().remove('REG_SETUP:' + secretHash_(ticket, 'reg-setup'));
    audit_(p.participant_id, 'PARTICIPANT_ACCOUNT_CREATED', 'PARTICIPANT', p.participant_id, 'Tài khoản được kích hoạt sau khi xác thực số điện thoại. Tên đăng nhập mặc định là số điện thoại.');
    var openRoundNo = getCurrentlyOpenRoundNo_();
    return { ok: true, token: login.token, participant: { participantId: p.participant_id, fullName: p.full_name, unit: p.unit, username: payload.phone }, openRoundNo: openRoundNo, cancelledAttemptIds: login.cancelledAttemptIds || [], message: 'Đăng ký hoàn tất. Tài khoản đã được kích hoạt và bạn đã đăng nhập.' };
  } finally { lock.releaseLock(); }
}

/** Đăng nhập các lần tiếp theo bằng số điện thoại/tên đăng nhập và mật khẩu. */
function participantLogin(username, password) {
  assertInitialized_();
  var identity = phoneComparable_(username);
  if (!identity || !String(password || '')) throw new Error('Vui lòng nhập số điện thoại/tên đăng nhập và mật khẩu.');
  var cache = CacheService.getScriptCache();
  var failKey = 'PLOGIN_FAILS:' + secretHash_(identity, 'participant-login');
  var lockedUntil = Number(cache.get(failKey + ':LOCK') || 0);
  if (Date.now() < lockedUntil) throw new Error('Đăng nhập tạm thời bị khóa do có nhiều lần nhập sai. Vui lòng thử lại sau 15 phút.');
  var candidates = readRows_('Participants').filter(function (p) { return phoneComparable_(p.username || p.phone) === identity || phoneComparable_(p.phone) === identity; });
  var p = candidates.length === 1 ? candidates[0] : null;
  var valid = !!(p && p.status === 'APPROVED' && p.account_status === 'ACTIVE' && p.phone_verified_at && p.password_salt && p.password_hash && hashParticipantPassword_(password, p.password_salt) === p.password_hash);
  if (!valid) {
    var fails = Number(cache.get(failKey) || 0) + 1; cache.put(failKey, String(fails), 900);
    if (fails >= 8) { cache.put(failKey + ':LOCK', String(Date.now() + 900000), 900); cache.remove(failKey); }
    throw new Error('Thông tin đăng nhập không chính xác hoặc tài khoản chưa được kích hoạt.');
  }
  var notice = getPublishedPrivacyNotice_();
  if (!notice) throw new Error('Cuộc thi hiện chưa có thông báo quyền riêng tư được công bố. Vui lòng liên hệ Ban Tổ chức.');
  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    p = findById_('Participants', 'participant_id', p.participant_id);
    if (!p || p.status !== 'APPROVED' || p.account_status !== 'ACTIVE' || !p.phone_verified_at || hashParticipantPassword_(password, p.password_salt) !== p.password_hash) throw new Error('Thông tin tài khoản vừa thay đổi. Vui lòng đăng nhập lại.');
    var hasConsent = !!getParticipantCurrentConsent_(p.participant_id, notice.noticeVersion);
    cache.remove(failKey); cache.remove(failKey + ':LOCK');
    if (!hasConsent) {
      // Do not create a new session or cancel an existing exam attempt until the participant accepts this contest's notice.
      var consentTicket = Utilities.getUuid().replace(/-/g, '') + Utilities.getUuid().replace(/-/g, '');
      cache.put('CONSENT_LOGIN:' + secretHash_(consentTicket, 'consent-login'), JSON.stringify({ participantId: p.participant_id, noticeVersion: notice.noticeVersion, issuedAt: Date.now() }), 600);
      return { ok: true, needsContestConsent: true, consentTicket: consentTicket, currentPrivacyNotice: notice, participant: { participantId: p.participant_id, fullName: p.full_name, unit: p.unit, username: p.username || p.phone } };
    }
    var login = completeParticipantLoginLocked_(p, 'PARTICIPANT_LOGIN');
    return { ok: true, token: login.token, sessionVersion: login.sessionVersion, cancelledAttemptIds: login.cancelledAttemptIds, participant: { participantId: p.participant_id, fullName: p.full_name, unit: p.unit, username: p.username || p.phone }, openRoundNo: getCurrentlyOpenRoundNo_() };
  } finally { lock.releaseLock(); }
}

/** Bắt đầu quy trình quên mật khẩu qua OTP SMS. */
function requestParticipantPasswordReset(phone) {
  assertInitialized_();
  phone = normalizePhone_(phone);
  if (!/^\+?[0-9]{9,15}$/.test(phone)) throw new Error('Số điện thoại không hợp lệ.');
  var p = readRows_('Participants').filter(function (x) { return phoneComparable_(x.phone) === phoneComparable_(phone) && x.account_status === 'ACTIVE'; })[0];
  if (!p || p.status !== 'APPROVED' || !p.phone_verified_at) throw new Error('Không tìm thấy tài khoản đang hoạt động với số điện thoại này.');
  var ticket = Utilities.getUuid().replace(/-/g, '') + Utilities.getUuid().replace(/-/g, '');
  twilioSendVerification_(phone);
  CacheService.getScriptCache().put('PWD_RESET:' + secretHash_(ticket, 'pwd-reset'), JSON.stringify({ participantId: p.participant_id, phone: phone, createdAt: Date.now() }), 600);
  updateById_('Participants', 'participant_id', p.participant_id, { password_reset_requested_at: nowIso_() });
  return { ok: true, resetTicket: ticket, maskedPhone: maskPhone_(phone), expiresInSeconds: 600 };
}

function completeParticipantPasswordReset(resetTicket, otpCode, newPassword, confirmPassword) {
  assertInitialized_();
  var key = 'PWD_RESET:' + secretHash_(String(resetTicket || ''), 'pwd-reset');
  var raw = CacheService.getScriptCache().get(key);
  if (!raw) throw new Error('Phiên khôi phục mật khẩu đã hết hạn. Vui lòng yêu cầu mã xác thực mới.');
  var payload = JSON.parse(raw);
  validateParticipantPassword_(newPassword);
  if (String(newPassword || '') !== String(confirmPassword || '')) throw new Error('Mật khẩu nhập lại chưa trùng khớp.');
  if (!twilioCheckVerification_(payload.phone, otpCode)) throw new Error('Mã xác thực không chính xác hoặc đã hết hạn.');
  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    var p = findById_('Participants', 'participant_id', payload.participantId);
    if (!p || p.status !== 'APPROVED' || p.account_status !== 'ACTIVE' || phoneComparable_(p.phone) !== phoneComparable_(payload.phone)) throw new Error('Tài khoản không còn đủ điều kiện khôi phục.');
    var salt = Utilities.getUuid().replace(/-/g, '');
    updateById_('Participants', 'participant_id', p.participant_id, { password_salt: salt, password_hash: hashParticipantPassword_(newPassword, salt), session_version: Number(p.session_version || 1) + 1, password_reset_requested_at: '', registration_ticket_hash: '' });
    CacheService.getScriptCache().remove(key);
    audit_(p.participant_id, 'PARTICIPANT_PASSWORD_RESET', 'PARTICIPANT', p.participant_id, 'Đổi mật khẩu sau khi xác thực OTP số điện thoại; các phiên đăng nhập cũ bị thu hồi.');
    return { ok: true, message: 'Đã đặt lại mật khẩu. Vui lòng đăng nhập bằng mật khẩu mới.' };
  } finally { lock.releaseLock(); }
}

/** Cơ chế mã dự thi cấp thủ công đã được ngừng hỗ trợ. */
function adminIssueAccessCode(token, participantId) {
  requireAdmin_(token);
  throw new Error('Cơ chế cấp mã dự thi thủ công đã ngừng. Thí sinh tự tạo tài khoản bằng số điện thoại, mật khẩu và OTP SMS.');
}

function getRegistrationTicket_(ticket) {
  if (!ticket || String(ticket).length < 20) throw new Error('Phiên đăng ký không hợp lệ. Vui lòng thực hiện lại bước thông tin cá nhân.');
  var key = 'REG_SETUP:' + secretHash_(ticket, 'reg-setup');
  var raw = CacheService.getScriptCache().get(key);
  if (!raw) throw new Error('Phiên đăng ký đã hết hạn. Vui lòng thực hiện lại bước thông tin cá nhân.');
  var payload = JSON.parse(raw);
  if (Date.now() - Number(payload.issuedAt || 0) > 600000) { CacheService.getScriptCache().remove(key); throw new Error('Phiên đăng ký đã hết hạn.'); }
  return payload;
}

function completeParticipantLoginLocked_(p, eventName) {
  var oldVersion = Number(p.session_version || 1), newVersion = oldVersion + 1;
  updateById_('Participants', 'participant_id', p.participant_id, { session_version: newVersion, last_login_at: nowIso_() });
  var activeAttempts = readRows_('Attempts').filter(function (a) { return a.participant_id === p.participant_id && a.status === 'IN_PROGRESS'; });
  var cancelledIds = [];
  activeAttempts.forEach(function (a) { cancelAttemptForNewSession_(a, p.participant_id, 'Đăng nhập thành công trên phiên mới. Lượt thi đang làm trước đó bị hủy theo quy chế; phải bắt đầu lại từ câu 1.', 'SESSION_REPLACED_LOGIN'); cancelledIds.push(a.attempt_id); });
  var token = createSession_('PARTICIPANT', p.participant_id, newVersion);
  writeExamEvent_(p.participant_id, '', 0, eventName || 'PARTICIPANT_LOGIN', 0, 'Đăng nhập tài khoản bằng số điện thoại và mật khẩu; session version ' + newVersion + '.', 'NEW');
  audit_(p.participant_id, eventName || 'PARTICIPANT_LOGIN', 'PARTICIPANT', p.participant_id, 'Đăng nhập thành công. Phiên cũ bị thu hồi; số lượt đang làm bị hủy: ' + cancelledIds.length + '.');
  return { token: token, sessionVersion: newVersion, cancelledAttemptIds: cancelledIds };
}

function validateParticipantPassword_(password) {
  password = String(password || '');
  if (password.length < 8 || password.length > 128) throw new Error('Mật khẩu phải có từ 8 đến 128 ký tự.');
  if (!/[A-Za-zÀ-ỹ]/.test(password) || !/[0-9]/.test(password)) throw new Error('Mật khẩu cần có ít nhất một chữ cái và một chữ số.');
}

function hashParticipantPassword_(password, salt) {
  var props = PropertiesService.getScriptProperties();
  var pepper = props.getProperty('PARTICIPANT_PASSWORD_PEPPER');
  if (!pepper) { pepper = Utilities.getUuid() + Utilities.getUuid(); props.setProperty('PARTICIPANT_PASSWORD_PEPPER', pepper); }
  var bytes = Utilities.computeHmacSha256Signature(String(salt) + ':' + String(password), pepper);
  for (var i = 0; i < 4096; i++) bytes = Utilities.computeHmacSha256Signature(bytes, pepper + ':' + salt);
  return Utilities.base64EncodeWebSafe(bytes);
}

function maskPhone_(phone) { var s = String(phone || ''); if (s.length <= 5) return s; return s.substring(0, 3) + '•'.repeat(Math.max(3, s.length - 5)) + s.slice(-2); }
function phoneToE164_(phone) {
  var s = normalizePhone_(phone);
  if (/^0\d{9}$/.test(s)) return '+84' + s.substring(1);
  if (/^84\d{9}$/.test(s)) return '+' + s;
  if (/^\+\d{9,15}$/.test(s)) return s;
  throw new Error('Số điện thoại cần ở định dạng Việt Nam 10 số hoặc quốc tế E.164 để nhận OTP.');
}
function getTwilioConfig_() {
  var p = PropertiesService.getScriptProperties();
  return { accountSid: p.getProperty('TWILIO_ACCOUNT_SID') || '', authToken: p.getProperty('TWILIO_AUTH_TOKEN') || '', serviceSid: p.getProperty('TWILIO_VERIFY_SERVICE_SID') || '' };
}
function getPhoneVerificationProviderStatus() {
  var c = getTwilioConfig_();
  return { configured: !!(c.accountSid && c.authToken && c.serviceSid), provider: 'TWILIO_VERIFY' };
}
function twilioVerifyRequest_(phone, params, endpoint) {
  var c = getTwilioConfig_();
  if (!c.accountSid || !c.authToken || !c.serviceSid) throw new Error('Dịch vụ xác thực SMS chưa được cấu hình. Ban quản trị cần thiết lập TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN và TWILIO_VERIFY_SERVICE_SID trong Script Properties trước khi mở đăng ký tài khoản.');
  var e164 = phoneToE164_(phone);
  var url = 'https://verify.twilio.com/v2/Services/' + encodeURIComponent(c.serviceSid) + '/' + endpoint;
  var response = UrlFetchApp.fetch(url, { method: 'post', payload: Object.assign({ To: e164 }, params || {}), contentType: 'application/x-www-form-urlencoded', headers: { Authorization: 'Basic ' + Utilities.base64Encode(c.accountSid + ':' + c.authToken) }, muteHttpExceptions: true });
  var status = response.getResponseCode();
  var body = {}; try { body = JSON.parse(response.getContentText() || '{}'); } catch (e) {}
  if (status < 200 || status >= 300) {
    var safeMessage = status === 429 ? 'Dịch vụ SMS đang giới hạn yêu cầu. Vui lòng thử lại sau.' : 'Không thể gửi/xác thực OTP. Vui lòng kiểm tra số điện thoại hoặc cấu hình dịch vụ SMS.';
    console.error('Twilio Verify error HTTP ' + status + ': ' + String(body.message || '').substring(0, 250));
    throw new Error(safeMessage);
  }
  return body;
}
function twilioSendVerification_(phone) {
  var throttleKey = 'OTP_SEND:' + secretHash_(phoneComparable_(phone), 'otp-send');
  var cache = CacheService.getScriptCache();
  var lastSent = Number(cache.get(throttleKey) || 0);
  if (Date.now() - lastSent < 60000) throw new Error('Vui lòng đợi ít nhất 60 giây trước khi yêu cầu gửi lại mã OTP.');
  var result = twilioVerifyRequest_(phone, { Channel: 'sms' }, 'Verifications');
  if (result.status !== 'pending') throw new Error('Dịch vụ SMS chưa xác nhận gửi mã. Vui lòng thử lại.');
  cache.put(throttleKey, String(Date.now()), 60);
  return { ok: true };
}
function twilioCheckVerification_(phone, code) {
  code = String(code || '').replace(/\s/g, '');
  if (!/^\d{4,10}$/.test(code)) return false;
  var result = twilioVerifyRequest_(phone, { Code: code }, 'VerificationCheck');
  return String(result.status || '').toLowerCase() === 'approved';
}

/** Endpoint legacy bị vô hiệu hóa: chỉ còn tài khoản số điện thoại/mật khẩu. */
function participantLogout(token) {
  removeSession_(token);
  return { ok: true };
}

/** Dang nhap Ban To chuc. Mat khau ban dau tao boi initializeSystem(). */
/** Dang nhap Ban To chuc. Mat khau ban dau tao boi initializeSystem(). */
function adminLogin(password) {
  assertInitialized_();
  var lock = LockService.getScriptLock();
  lock.waitLock(15000);
  try {
    var cache = CacheService.getScriptCache();
    var lockedUntil = Number(cache.get('ADMIN_LOGIN_LOCK_UNTIL') || 0);
    if (Date.now() < lockedUntil) throw new Error('Dang nhap quan tri tam thoi bi khoa. Vui long thu lai sau.');
    var props = PropertiesService.getScriptProperties();
    var salt = props.getProperty('ADMIN_PASSWORD_SALT');
    var hash = props.getProperty('ADMIN_PASSWORD_HASH');
    if (!salt || !hash || secretHash_(String(password || ''), salt) !== hash) {
      var fails = Number(cache.get('ADMIN_LOGIN_FAILS') || 0) + 1;
      cache.put('ADMIN_LOGIN_FAILS', String(fails), APP.ADMIN_LOCK_SECONDS);
      if (fails >= APP.ADMIN_FAIL_LIMIT) {
        cache.put('ADMIN_LOGIN_LOCK_UNTIL', String(Date.now() + APP.ADMIN_LOCK_SECONDS * 1000), APP.ADMIN_LOCK_SECONDS);
        cache.remove('ADMIN_LOGIN_FAILS');
      }
      throw new Error('Mat khau quan tri khong chinh xac.');
    }
    cache.remove('ADMIN_LOGIN_FAILS');
    cache.remove('ADMIN_LOGIN_LOCK_UNTIL');
    var sessionVersion = Number(props.getProperty('ADMIN_SESSION_VERSION') || 1);
    var token = createSession_('ADMIN', 'ORGANIZER', sessionVersion);
    audit_('ADMIN', 'ADMIN_LOGIN', 'SESSION', 'ORGANIZER', 'Dang nhap thanh cong. Session version ' + sessionVersion + '.');
    return { ok: true, token: token, expiresInSeconds: APP.SESSION_TTL, sessionVersion: sessionVersion };
  } finally { lock.releaseLock(); }
}

function adminLogout(token) {
  requireAdmin_(token);
  removeSession_(token);
  audit_('ADMIN', 'ADMIN_LOGOUT', 'SESSION', 'ORGANIZER', 'Dang xuat.');
  return { ok: true };
}

function adminChangePassword(token, currentPassword, newPassword) {
  var lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    requireAdmin_(token); // Revalidate after acquiring the lock.
    var props = PropertiesService.getScriptProperties();
    var oldSalt = props.getProperty('ADMIN_PASSWORD_SALT');
    if (!oldSalt || secretHash_(String(currentPassword || ''), oldSalt) !== props.getProperty('ADMIN_PASSWORD_HASH')) throw new Error('Mat khau hien tai khong dung.');
    newPassword = String(newPassword || '');
    if (newPassword.length < 20) throw new Error('Mat khau moi phai co it nhat 20 ky tu. Nen dung chuoi ngau nhien dai.');
    if (newPassword === String(currentPassword || '')) throw new Error('Mat khau moi phai khac mat khau hien tai.');
    var salt = Utilities.getUuid();
    var nextSessionVersion = Number(props.getProperty('ADMIN_SESSION_VERSION') || 1) + 1;
    props.setProperties({ ADMIN_PASSWORD_SALT: salt, ADMIN_PASSWORD_HASH: secretHash_(newPassword, salt), ADMIN_SESSION_VERSION: String(nextSessionVersion) });
    audit_('ADMIN', 'CHANGE_ADMIN_PASSWORD', 'SYSTEM', 'ADMIN', 'Thay doi mat khau quan tri; tat ca phien BTC truoc do da bi thu hoi. Session version moi: ' + nextSessionVersion + '.');
    return { ok: true, mustLoginAgain: true, message: 'Da doi mat khau. Tat ca phien Ban To chuc cu da bi thu hoi; hay dang nhap lai bang mat khau moi.' };
  } finally { lock.releaseLock(); }
}

function adminGetDashboard(token) {
  requireAdmin_(token);
  var participants = readRows_('Participants');
  var questions = readRows_('Questions');
  var attempts = readRows_('Attempts');
  var rounds = readRows_('Rounds');
  return {
    participants: participants.length,
    approvedParticipants: participants.filter(function (x) { return x.status === 'APPROVED'; }).length,
    pendingParticipants: participants.filter(function (x) { return x.status === 'PENDING'; }).length,
    questions: questions.filter(function (x) { return x.status !== 'ARCHIVED'; }).length,
    approvedQuestions: questions.filter(function (x) { return x.status === 'APPROVED' && !bool_(x.is_spare); }).length,
    draftQuestions: questions.filter(function (x) { return x.status === 'DRAFT' && !bool_(x.is_spare); }).length,
    spareQuestions: questions.filter(function (x) { return bool_(x.is_spare) && x.status !== 'ARCHIVED'; }).length,
    submittedAttempts: attempts.filter(function (x) { return x.status === 'SUBMITTED'; }).length,
    finalLeaderboardPublished: getSetting_('FINAL_LEADERBOARD_PUBLISHED') === 'true',
    activeCompetition: publicActiveCompetition_(),
    rounds: rounds.map(function (r) {
      var item = publicRound_(r);
      item.approvedQuestionCount = questions.filter(function (q) { return Number(q.round_no) === Number(r.round_no) && q.status === 'APPROVED' && !bool_(q.is_spare); }).length;
      item.hasAttempts = attempts.some(function (a) { return Number(a.round_no) === Number(r.round_no); });
      item.configEditable = r.status === 'DRAFT' && !item.hasAttempts;
      return item;
    })
  };
}

function adminGetPhoneAuthStatus(token) { requireAdmin_(token); return getPhoneVerificationProviderStatus(); }

function adminPhoneForDisplay_(value) {
  var phone = String(value === null || value === undefined ? '' : value).trim();
  // Sheets can coerce a domestic 10-digit mobile number to a 9-digit numeric value and drop its leading zero.
  if (/^[1-9][0-9]{8}$/.test(phone)) phone = '0' + phone;
  return phone;
}

function adminListParticipants(token) {
  requireAdmin_(token);
  var notice = getPublishedPrivacyNotice_(), version = notice ? String(notice.noticeVersion) : '';
  var consentById = {};
  if (version) readRows_('ParticipantConsents').forEach(function (c) { if (String(c.notice_version) === version && c.status !== 'REVOKED') consentById[String(c.participant_id)] = c; });
  return readRows_('Participants').map(function (p) {
    var consent = consentById[String(p.participant_id)] || null;
    // Backward compatibility: legacy active-workspace consent is mirrored during migration.
    var legacyMatches = !!(version && p.privacy_consent_at && String(p.privacy_notice_version || '') === version);
    return {
      participantId: p.participant_id, fullName: p.full_name, dob: p.dob, unit: p.unit,
      phone: adminPhoneForDisplay_(p.phone || p.username), status: p.status, createdAt: p.created_at, approvedAt: p.approved_at,
      awardEligible: participantIsAwardEligible_(p), awardEligibilityReason: p.award_eligibility_reason || '',
      privacyConsentAt: consent ? consent.consent_at : (legacyMatches ? p.privacy_consent_at : ''),
      privacyNoticeVersion: consent ? consent.notice_version : (legacyMatches ? version : ''),
      needsPrivacyRenewal: !!notice && !(consent || legacyMatches),
      username: adminPhoneForDisplay_(p.username || p.phone), accountStatus: p.account_status || 'NOT_CREATED', phoneVerifiedAt: p.phone_verified_at || '',
      registrationSource: p.registration_source || 'BTC_ROSTER_LEGACY', lastLoginAt: p.last_login_at || '', hasPassword: !!p.password_hash, notes: p.notes || ''
    };
  });
}

/** Ghi nhan lai su dong y sau khi thi sinh da doc va dong y voi phien ban thong bao moi. */
function adminRenewParticipantConsent(token, participantId, participantConfirmed) {
  requireAdmin_(token);
  if (participantConfirmed !== true) throw new Error('Chi cap nhat sau khi thi sinh da duoc thong bao va xac nhan dong y.');
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    var notice = getPublishedPrivacyNotice_();
    if (!notice) throw new Error('Chua co thong bao quyen rieng tu hien hanh duoc xuat ban.');
    var p = findById_('Participants', 'participant_id', participantId);
    if (!p) throw new Error('Khong tim thay thi sinh.');
    var active = readRows_('Attempts').some(function (a) { return a.participant_id === participantId && a.status === 'IN_PROGRESS'; });
    if (active) throw new Error('Thi sinh dang co luot thi chua ket thuc. Khong the thay doi phien ban dong y luc nay.');
    if (getParticipantCurrentConsent_(participantId, notice.noticeVersion)) return { ok: true, unchanged: true, version: notice.noticeVersion };
    var now = nowIso_();
    recordParticipantConsent_(participantId, notice.noticeVersion, 'ADMIN_CONFIRMED_BY_PARTICIPANT', now);
    updateById_('Participants', 'participant_id', participantId, { session_version: Number(p.session_version || 1) + 1 });
    audit_('ADMIN', 'RENEW_PRIVACY_CONSENT', 'PARTICIPANT', participantId, 'Ghi nhan thi sinh da doc va dong y voi thong bao ' + notice.noticeVersion + ' cua cuoc thi dang kich hoat.');
    return { ok: true, version: notice.noticeVersion, consentAt: now };
  } finally { lock.releaseLock(); }
}

function adminCreateParticipant(token, form) {
  requireAdmin_(token);
  form = form || {};
  var fullName = normalizeName_(form.fullName), dob = String(form.dob || '').trim(), phone = normalizePhone_(form.phone);
  var status = form.status === 'APPROVED' ? 'APPROVED' : 'PENDING';
  if (!fullName || fullName.length > APP.MAX_NAME || !isIsoDate_(dob)) throw new Error('Họ tên hoặc ngày sinh không hợp lệ.');
  if (!/^\+?[0-9]{9,15}$/.test(phone)) throw new Error('Số điện thoại không hợp lệ.');
  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    var rows = readRows_('Participants');
    if (rows.some(function (p) { return phoneComparable_(p.phone) === phoneComparable_(phone); })) throw new Error('Số điện thoại đã có trong danh sách đoàn viên.');
    if (rows.some(function (p) { return normalizeSearch_(p.full_name) === normalizeSearch_(fullName) && String(p.dob) === dob; })) throw new Error('Hồ sơ họ tên và ngày sinh đã tồn tại.');
    var id = 'BL27-' + Utilities.getUuid().replace(/-/g, '').substring(0, 10).toUpperCase(), now = nowIso_();
    appendObject_('Participants', { participant_id: id, full_name: fullName, dob: dob, unit: 'Chi đoàn thôn Ba Lăng', phone: phone, status: status, privacy_consent_at: '', privacy_notice_version: '', session_version: 1, code_salt: '', code_hash: '', created_at: now, approved_at: status === 'APPROVED' ? now : '', last_login_at: '', notes: 'Hồ sơ do BTC nhập để xác minh tư cách xếp hạng/nhận giải; thí sinh vẫn tự đăng ký tài khoản và xác thực số điện thoại trên website.', username: phone, password_salt: '', password_hash: '', account_status: 'NOT_CREATED', phone_verified_at: '', otp_requested_at: '', account_created_at: '', password_reset_requested_at: '', award_eligible: status === 'APPROVED' ? 'TRUE' : 'FALSE', award_eligibility_reason: status === 'APPROVED' ? 'Hồ sơ Chi đoàn thôn Ba Lăng do BTC xác nhận.' : 'Chờ BTC xác minh tư cách nhận giải.', award_verified_at: status === 'APPROVED' ? now : '', registration_source: 'BTC_ROSTER' });
    audit_('ADMIN', 'CREATE_ELIGIBLE_ROSTER', 'PARTICIPANT', id, 'Thêm hồ sơ vào danh sách đoàn viên đủ điều kiện; không cấp mã dự thi thủ công.');
    return { ok: true, participantId: id, status: status, accountStatus: 'NOT_CREATED' };
  } finally { lock.releaseLock(); }
}

function adminSetParticipantStatus(token, participantId, status, note) {
  requireAdmin_(token);
  if (['APPROVED', 'REJECTED', 'SUSPENDED', 'PENDING'].indexOf(status) < 0) throw new Error('Trang thai khong hop le.');
  var p = findById_('Participants', 'participant_id', participantId);
  if (!p) throw new Error('Khong tim thay thi sinh.');
  var patch = { status: status, notes: String(note || p.notes || '') };
  if (status !== p.status) patch.session_version = Number(p.session_version || 1) + 1;
  if (status === 'APPROVED' && p.status !== 'APPROVED') patch.approved_at = nowIso_();
  var isBtcRoster = p.registration_source === 'BTC_ROSTER' || p.registration_source === 'BTC_ROSTER_LEGACY' ||
    (!p.registration_source && String(p.award_eligible || '').trim() === '');
  if (status === 'APPROVED' && p.status === 'PENDING' && p.unit === 'Chi đoàn thôn Ba Lăng' && isBtcRoster) {
    patch.award_eligible = 'TRUE';
    patch.award_eligibility_reason = 'BTC duyệt hồ sơ Chi đoàn thôn Ba Lăng.';
    patch.award_verified_at = nowIso_();
  }
  updateById_('Participants', 'participant_id', participantId, patch);
  audit_('ADMIN', 'SET_PARTICIPANT_STATUS', 'PARTICIPANT', participantId, status + (note ? ' · ' + note : ''));
  return { ok: true };
}

/** BTC xác minh riêng tư cách xếp hạng/nhận giải; không thay đổi quyền dự thi. */
function adminSetParticipantAwardEligibility(token, participantId, eligible, note) {
  requireAdmin_(token);
  if (eligible !== true && eligible !== false) throw new Error('Trạng thái tư cách nhận giải không hợp lệ.');
  var p = findById_('Participants', 'participant_id', participantId);
  if (!p) throw new Error('Không tìm thấy thí sinh.');
  if (eligible) {
    if (p.unit !== 'Chi đoàn thôn Ba Lăng') throw new Error('Chỉ thí sinh thuộc Chi đoàn thôn Ba Lăng mới được xác minh đủ tư cách xếp hạng/nhận giải.');
    if (p.status !== 'APPROVED' || p.account_status !== 'ACTIVE' || !p.phone_verified_at) throw new Error('Thí sinh cần có hồ sơ được chấp nhận và tài khoản đã xác thực số điện thoại trước khi xác nhận tư cách nhận giải.');
  }
  var now = nowIso_();
  updateById_('Participants', 'participant_id', participantId, {
    award_eligible: eligible ? 'TRUE' : 'FALSE',
    award_eligibility_reason: cleanText_(note || (eligible ? 'BTC xác minh thuộc Chi đoàn thôn Ba Lăng.' : 'BTC thu hồi tư cách xếp hạng/nhận giải.'), 500),
    award_verified_at: eligible ? now : ''
  });
  audit_('ADMIN', eligible ? 'VERIFY_AWARD_ELIGIBILITY' : 'REVOKE_AWARD_ELIGIBILITY', 'PARTICIPANT', participantId,
    (eligible ? 'Xác nhận' : 'Thu hồi') + ' tư cách xếp hạng/nhận giải. ' + String(note || ''));
  return { ok: true, awardEligible: eligible };
}

/** Ma du thi chi hien thi mot lan trong ket qua tra ve cho admin. */
function adminListQuestions(token, roundNo) {
  requireAdmin_(token);
  return readRows_('Questions').filter(function (q) {
    return !roundNo || Number(q.round_no) === Number(roundNo);
  }).map(questionForAdmin_);
}

function adminSaveQuestion(token, data) {
  requireAdmin_(token);
  data = data || {};
  var id = String(data.questionId || '').trim();
  var roundNo = Number(data.roundNo);
  var options = data.options || [];
  if (!Number.isInteger(roundNo) || roundNo < 1 || roundNo > 12 || !findById_('Rounds', 'round_no', String(roundNo))) throw new Error('Vòng thi không tồn tại trong cuộc thi đang hoạt động.');
  if (!String(data.questionText || '').trim() || String(data.questionText).length > 1200) throw new Error('Noi dung cau hoi khong hop le.');
  if (!Array.isArray(options) || options.length !== 4 || options.some(function (x) { return !String(x || '').trim(); })) throw new Error('Can du 4 phuong an.');
  var correct = Number(data.correctOption);
  if ([1, 2, 3, 4].indexOf(correct) < 0) throw new Error('Dap an dung khong hop le.');
  var status = ['DRAFT', 'APPROVED', 'ARCHIVED'].indexOf(data.status) >= 0 ? data.status : 'DRAFT';
  if (status === 'APPROVED' && (!String(data.explanation || '').trim() || !String(data.source || '').trim())) throw new Error('Cau hoi muon duyet phai co giai thich va nguon tham khao.');
  if (!id) id = 'Q-' + Utilities.getUuid().replace(/-/g, '').substring(0, 12).toUpperCase();
  var existing = id ? findById_('Questions', 'question_id', id) : null;
  var targetRoundState = findById_('Rounds', 'round_no', String(roundNo));
  var targetHasAttempts = readRows_('Attempts').some(function (a) { return Number(a.round_no) === roundNo; });
  if (targetRoundState && (targetRoundState.status === 'OPEN' || targetRoundState.status === 'CLOSED' || targetHasAttempts)) throw new Error('Khong the them/sua cau hoi sau khi vong da mo hoac da co luot thi. Hay hoan tat kiem duyet truoc khi mo vong.');
  if (existing) {
    var originalRound = Number(existing.round_no);
    var originalState = findById_('Rounds', 'round_no', String(originalRound));
    var originalHasAttempts = readRows_('Attempts').some(function (a) { return Number(a.round_no) === originalRound; });
    if (originalState && (originalState.status === 'OPEN' || originalState.status === 'CLOSED' || originalHasAttempts)) throw new Error('Cau hoi da thuoc vong thi dang mo/da co luot thi nen khong the chuyen vong hoac sua.');
  }
  var row = {
    question_id: id, round_no: roundNo, is_spare: data.isSpare === true, status: status,
    difficulty: ['RECOGNITION', 'UNDERSTANDING', 'APPLICATION'].indexOf(data.difficulty) >= 0 ? data.difficulty : 'RECOGNITION',
    question_text: String(data.questionText).trim(), option_a: String(options[0]).trim(), option_b: String(options[1]).trim(),
    option_c: String(options[2]).trim(), option_d: String(options[3]).trim(), correct_option: correct,
    explanation: String(data.explanation || '').trim(), source: String(data.source || '').trim(),
    created_at: existing ? existing.created_at : nowIso_(), updated_at: nowIso_()
  };
  if (existing) updateById_('Questions', 'question_id', id, row); else appendObject_('Questions', row);
  audit_('ADMIN', existing ? 'UPDATE_QUESTION' : 'CREATE_QUESTION', 'QUESTION', id, 'Vong ' + roundNo + ' · ' + status);
  return { ok: true, questionId: id };
}

function adminDeleteQuestion(token, questionId) {
  requireAdmin_(token);
  var q = findById_('Questions', 'question_id', questionId);
  if (!q) throw new Error('Khong tim thay cau hoi.');
  var roundState = findById_('Rounds', 'round_no', String(q.round_no));
  var roundHasAttempts = readRows_('Attempts').some(function (a) { return Number(a.round_no) === Number(q.round_no); });
  if (roundState && (roundState.status === 'OPEN' || roundState.status === 'CLOSED' || roundHasAttempts)) throw new Error('Khong the luu tru cau hoi cua vong da mo hoac da co luot thi.');
  updateById_('Questions', 'question_id', questionId, { status: 'ARCHIVED', updated_at: nowIso_() });
  audit_('ADMIN', 'ARCHIVE_QUESTION', 'QUESTION', questionId, 'Luu tru cau hoi; khong xoa vat ly.');
  return { ok: true };
}

/** Xoa vat ly cau hoi chi khi vong van la ban nhap va chua co bat ky luot thi nao tham chieu den vong/cau hoi. */
function adminPermanentlyDeleteQuestion(token, questionId) {
  requireAdmin_(token);
  questionId = String(questionId || '').trim();
  if (!questionId) throw new Error('Thieu ma cau hoi can xoa.');
  var lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    requireAdmin_(token);
    var q = findById_('Questions', 'question_id', questionId);
    if (!q) throw new Error('Khong tim thay cau hoi.');
    var round = findById_('Rounds', 'round_no', String(q.round_no));
    if (!round || round.status !== 'DRAFT') throw new Error('Chi duoc xoa cau hoi khi vong thi van o trang thai BAN NHAP.');
    var attempts = readRows_('Attempts');
    var roundHasAttempts = attempts.some(function (a) { return Number(a.round_no) === Number(q.round_no); });
    var referencedByAttempt = attempts.some(function (a) {
      try { return JSON.parse(a.question_ids_json || '[]').indexOf(questionId) >= 0; } catch (e) { return false; }
    });
    if (roundHasAttempts || referencedByAttempt) throw new Error('Khong the xoa cau hoi cua vong da phat sinh luot thi. Hay dung nut Luu tru neu can an khoi ngan hang.');
    var sh = getSheet_('Questions');
    var values = sh.getDataRange().getValues();
    if (!values.length) throw new Error('Bang ngan hang cau hoi dang trong.');
    var headers = values[0].map(String), idIndex = headers.indexOf('question_id'), rowIndex = -1;
    if (idIndex < 0) throw new Error('Khong tim thay cot ma cau hoi.');
    for (var i = 1; i < values.length; i++) {
      if (String(values[i][idIndex]) === questionId) { rowIndex = i + 1; break; }
    }
    if (rowIndex < 2) throw new Error('Khong tim thay dong cau hoi de xoa.');
    sh.deleteRow(rowIndex);
    audit_('ADMIN', 'DELETE_QUESTION_PERMANENT', 'QUESTION', questionId, 'Xoa vat ly cau hoi khoi ngan hang; vong van o trang thai BAN NHAP va chua co luot thi.');
    return { ok: true, questionId: questionId, message: 'Da xoa vinh vien cau hoi ' + questionId + '.' };
  } finally { lock.releaseLock(); }
}

/** Bo sung cac cau hoi mau chinh thuc con thieu vao ngan hang cu; khong ghi de cau da co va khong them vao vong da mo. */
function adminEnsureSeedQuestionBank(token) {
  requireAdmin_(token);
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    requireAdmin_(token);
    var existing = readRows_('Questions'), byId = {};
    existing.forEach(function (q) { byId[String(q.question_id)] = true; });
    var seeds = getSeedQuestions_(), missing = seeds.filter(function (q) { return !byId[String(q.id)]; });
    if (!missing.length) return { ok: true, added: 0, total: seeds.length, message: 'Toan bo ' + seeds.length + ' cau hoi trong bo ngan hang da co.' };
    var rounds = readRows_('Rounds'), attempts = readRows_('Attempts');
    var blocked = [];
    missing.forEach(function (q) {
      var round = rounds.filter(function (r) { return Number(r.round_no) === Number(q.round); })[0];
      var hasAttempts = attempts.some(function (a) { return Number(a.round_no) === Number(q.round); });
      if (!round || round.status !== 'DRAFT' || hasAttempts) blocked.push(Number(q.round));
    });
    if (blocked.length) throw new Error('Con cau hoi mau chua co trong Vong ' + blocked.filter(function (x,i,a){return a.indexOf(x)===i;}).join(', ') + ', nhung cac vong nay da mo/da co luot thi. Khong tu dong them de tranh thay doi de thi.');
    var rows = missing.map(function (q) { return [q.id, q.round, !!q.spare, 'DRAFT', q.difficulty, q.text, q.options[0], q.options[1], q.options[2], q.options[3], q.correct, q.explanation, q.source, nowIso_(), nowIso_()]; });
    var sh = getSheet_('Questions');
    sh.getRange(sh.getLastRow() + 1, 1, rows.length, SCHEMAS.Questions.length).setValues(rows);
    audit_('ADMIN', 'ENSURE_SEED_QUESTION_BANK', 'QUESTION_BANK', 'SEED-2027', 'Bo sung ' + rows.length + ' cau con thieu; khong ghi de cau hoi do BTC da sua.');
    return { ok: true, added: rows.length, total: seeds.length, message: 'Da bo sung ' + rows.length + ' cau con thieu vao ngan hang o trang thai BAN NHAP.' };
  } finally { lock.releaseLock(); }
}

/** Configure number of knowledge questions and duration per round. Editable only before the round opens or receives attempts. */
function adminSaveRoundConfig(token, roundNo, questionCount, durationMinutes) {
  requireAdmin_(token);
  roundNo = Number(roundNo);
  questionCount = Number(questionCount);
  durationMinutes = Number(durationMinutes);
  if (!Number.isInteger(roundNo) || roundNo < 1 || roundNo > 12 || !findById_('Rounds', 'round_no', String(roundNo))) throw new Error('Vòng thi không tồn tại trong cuộc thi đang hoạt động.');
  if (!Number.isInteger(questionCount) || questionCount < APP.MIN_QUESTIONS_PER_ROUND || questionCount > APP.MAX_QUESTIONS_PER_ROUND) {
    throw new Error('So cau moi vong phai tu ' + APP.MIN_QUESTIONS_PER_ROUND + ' den ' + APP.MAX_QUESTIONS_PER_ROUND + '.');
  }
  if (!Number.isInteger(durationMinutes) || durationMinutes < 5 || durationMinutes > 120) throw new Error('Thoi gian moi vong phai tu 5 den 120 phut.');
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    var round = findById_('Rounds', 'round_no', String(roundNo));
    if (!round) throw new Error('Khong tim thay vong thi.');
    if (round.status !== 'DRAFT') throw new Error('Chi duoc doi so cau va thoi gian khi vong dang o trang thai BAN NHAP.');
    var hasAttempts = readRows_('Attempts').some(function (a) { return Number(a.round_no) === roundNo; });
    if (hasAttempts) throw new Error('Vong da co luot thi. Khong the doi cau hinh de bao toan lich su.');
    var approved = readRows_('Questions').filter(function (q) { return Number(q.round_no) === roundNo && q.status === 'APPROVED' && !bool_(q.is_spare); }).length;
    updateById_('Rounds', 'round_no', String(roundNo), {
      question_count: questionCount,
      duration_seconds: durationMinutes * 60,
      updated_at: nowIso_()
    });
    audit_('ADMIN', 'UPDATE_ROUND_CONFIG', 'ROUND', String(roundNo), 'So cau: ' + questionCount + '; thoi gian: ' + durationMinutes + ' phut; cau da duyet: ' + approved + '.');
    return { ok: true, roundNo: roundNo, questionCount: questionCount, durationMinutes: durationMinutes, approvedQuestionCount: approved, readyToOpen: approved >= questionCount };
  } finally { lock.releaseLock(); }
}

function adminSetRoundState(token, roundNo, status) {
  requireAdmin_(token);
  roundNo = Number(roundNo);
  if (!Number.isInteger(roundNo) || roundNo < 1 || roundNo > 12 || !findById_('Rounds', 'round_no', String(roundNo)) || ['DRAFT', 'OPEN', 'CLOSED'].indexOf(status) < 0) throw new Error('Tham số vòng thi không hợp lệ.');
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    var current = findById_('Rounds', 'round_no', String(roundNo));
    if (!current) throw new Error('Khong tim thay vong thi.');
    if (current.status === 'CLOSED' && status !== 'CLOSED') throw new Error('Vong da dong la trang thai cuoi. Khong the mo lai bang thao tac thong thuong.');
    if (current.status === 'CLOSED' && status === 'CLOSED') return { ok: true, unchanged: true };
    if (status === 'OPEN') {
      if (bool_(current.leaderboard_published)) throw new Error('Vong thi da cong bo. Khong the mo lai.');
      var configuredStart = new Date(current.scheduled_at).getTime();
      var configuredEnd = new Date(current.end_at || '').getTime();
      if (!isFinite(configuredStart) || !isFinite(configuredEnd) || configuredEnd <= configuredStart) throw new Error('Can cau hinh ngay gio bat dau va ket thuc hop le truoc khi mo vong.');
      if (Date.now() >= configuredEnd) throw new Error('Khung gio ket thuc cua vong da qua. Hay cap nhat lich truoc khi mo vong.');
      if (roundNo > 1) {
        var previous = findById_('Rounds', 'round_no', String(roundNo - 1));
        if (!previous || previous.status !== 'CLOSED') throw new Error('Can dong vong ' + (roundNo - 1) + ' truoc khi mo vong ' + roundNo + '.');
      }
      var requiredCount = getRoundQuestionCount_(current);
      var approved = readRows_('Questions').filter(function (q) { return Number(q.round_no) === roundNo && q.status === 'APPROVED' && !bool_(q.is_spare); });
      if (approved.length < requiredCount) throw new Error('Vong nay can ' + requiredCount + ' cau hoi chinh thuc da duyet. Hien co ' + approved.length + ' cau.');
      var opened = readRows_('Rounds').some(function (r) { return Number(r.round_no) !== roundNo && r.status === 'OPEN'; });
      if (opened) throw new Error('Dang co vong thi khac dang mo. Hay dong vong do truoc.');
      updateById_('Rounds', 'round_no', String(roundNo), { status: status, prediction_open: true, updated_at: nowIso_() });
    } else if (status === 'CLOSED') {
      if (current.status !== 'OPEN') throw new Error('Chi co the dong vong dang mo.');
      var roundAttempts = readRows_('Attempts').filter(function (a) { return Number(a.round_no) === roundNo; });
      var pending = roundAttempts.filter(function (a) { return a.status === 'IN_PROGRESS'; });
      pending.forEach(function (a) {
        if (Date.now() >= new Date(a.deadline_at).getTime()) autoSubmitAttemptOnServer_(a, 'AUTO_TIMEOUT_ROUND_CLOSURE');
        else updateById_('Attempts', 'attempt_id', a.attempt_id, { status: 'EXPIRED', suspicious_flags: appendFlag_(a.suspicious_flags, 'ROUND_CLOSED_BEFORE_ATTEMPT_DEADLINE') });
      });
      roundAttempts = readRows_('Attempts').filter(function (a) { return Number(a.round_no) === roundNo; });
      var submittedParticipantIds = {};
      roundAttempts.forEach(function (a) { if (a.status === 'SUBMITTED') submittedParticipantIds[a.participant_id] = true; });
      var predictions = readRows_('Predictions').filter(function (p) { return Number(p.round_no) === roundNo; });
      predictions.forEach(function (p) {
        if (!bool_(p.locked)) {
          if (submittedParticipantIds[p.participant_id] && String(p.predicted_perfect_count) !== '') {
            updateById_('Predictions', 'prediction_id', p.prediction_id, { locked: true });
          } else {
            updateById_('Predictions', 'prediction_id', p.prediction_id, { predicted_perfect_count: '', locked: true });
          }
        }
      });
      updateById_('Rounds', 'round_no', String(roundNo), {
        status: 'CLOSED', prediction_open: false,
        actual_perfect_count: roundAttempts.filter(function (a) { return a.status === 'SUBMITTED' && Number(a.score) === 100; }).length,
        updated_at: nowIso_()
      });
      setSetting_('FINAL_LEADERBOARD_PUBLISHED', 'false');
    } else {
      var roundAttempts2 = readRows_('Attempts').filter(function (a) { return Number(a.round_no) === roundNo; });
      if (roundAttempts2.length) throw new Error('Vong da co luot thi. Hay dong vong thay vi dua ve ban nhap de bao toan lich su.');
      updateById_('Rounds', 'round_no', String(roundNo), { status: 'DRAFT', prediction_open: false, updated_at: nowIso_() });
      setSetting_('FINAL_LEADERBOARD_PUBLISHED', 'false');
    }
    audit_('ADMIN', 'SET_ROUND_STATE', 'ROUND', String(roundNo), status);
    return { ok: true };
  } finally { lock.releaseLock(); }
}

function adminPublishRoundLeaderboard(token, roundNo, publish) {
  requireAdmin_(token);
  roundNo = Number(roundNo);
  var r = findById_('Rounds', 'round_no', String(roundNo));
  if (!r) throw new Error('Khong tim thay vong thi.');
  if (publish && r.status !== 'CLOSED') throw new Error('Chi cong bo khi vong thi da dong va duoc kiem tra.');
  updateById_('Rounds', 'round_no', String(roundNo), { leaderboard_published: !!publish, updated_at: nowIso_() });
  if (!publish) setSetting_('FINAL_LEADERBOARD_PUBLISHED', 'false');
  audit_('ADMIN', publish ? 'PUBLISH_ROUND_LEADERBOARD' : 'UNPUBLISH_ROUND_LEADERBOARD', 'ROUND', String(roundNo), publish ? 'Cong bo bang xep hang.' : 'Thu hoi cong bo.');
  return { ok: true };
}

function adminPublishFinalLeaderboard(token, publish) {
  requireAdmin_(token);
  var rounds = readRows_('Rounds');
  var allClosed = rounds.length >= 1 && rounds.every(function (r) { return r.status === 'CLOSED'; });
  if (publish && !allClosed) throw new Error('Chỉ công bố bảng tổng khi tất cả ' + rounds.length + ' vòng thi của cuộc thi hiện tại đã đóng.');
  setSetting_('FINAL_LEADERBOARD_PUBLISHED', publish ? 'true' : 'false');
  audit_('ADMIN', publish ? 'PUBLISH_FINAL_LEADERBOARD' : 'UNPUBLISH_FINAL_LEADERBOARD', 'LEADERBOARD', 'ALL', publish ? 'Cong bo bang tong.' : 'Thu hoi bang tong.');
  return { ok: true };
}

function adminListAttempts(token, roundNo) {
  requireAdmin_(token);
  var participants = readRows_('Participants');
  var names = {};
  participants.forEach(function (p) { names[p.participant_id] = p.full_name; });
  // Predictions are stored separately from Attempts. Join by participant + round so the BTC result table
  // shows the exact prediction locked with that submitted attempt, without exposing drafts to public boards.
  var predictionByKey = {};
  readRows_('Predictions').forEach(function (p) {
    var key = String(p.participant_id || '') + '|' + Number(p.round_no || 0);
    predictionByKey[key] = p;
  });
  return readRows_('Attempts').filter(function (a) { return !roundNo || Number(a.round_no) === Number(roundNo); }).map(function (a) {
    var questionCount = 0; try { questionCount = JSON.parse(a.question_ids_json || '[]').length; } catch (e) {}
    var prediction = predictionByKey[String(a.participant_id || '') + '|' + Number(a.round_no || 0)] || null;
    var predictionValue = a.status === 'SUBMITTED' && prediction && String(prediction.predicted_perfect_count) !== '' && isFinite(Number(prediction.predicted_perfect_count)) ? Number(prediction.predicted_perfect_count) : null;
    return { attemptId: a.attempt_id, participantId: a.participant_id, fullName: names[a.participant_id] || 'Khong ro', roundNo: Number(a.round_no), status: a.status, score: Number(a.score || 0), correctCount: Number(a.correct_count || 0), questionCount: questionCount || getRoundQuestionCount_(findById_('Rounds', 'round_no', String(a.round_no))), applicationCorrectCount: Number(a.application_correct_count || 0), predictedPerfectCount: predictionValue, predictionLocked: !!(prediction && bool_(prediction.locked)), predictionRecorded: predictionValue !== null, startedAt: a.started_at, submittedAt: a.submitted_at, timeTakenSeconds: Number(a.time_taken_seconds || 0), timeTakenLabel: 'Thời gian làm bài thực tế', suspiciousFlags: a.suspicious_flags || '', securityReviewStatus: a.security_review_status || 'NEW', securityReviewNote: a.security_review_note || '', receiptCode: a.receipt_code || '', submissionSource: a.submission_source || '' };
  });
}

/** BTC: tong hop dau hieu ky thuat cua tung luot thi. Canh bao khong tu dong ket luan gian lan. */
function adminGetExamMonitoring(token, roundNo) {
  requireAdmin_(token);
  roundNo = Number(roundNo || 0);
  var participants = readRows_('Participants'), names = {};
  participants.forEach(function (p) { names[p.participant_id] = p.full_name; });
  var events = readRows_('ExamEvents');
  var attempts = readRows_('Attempts').filter(function (a) { return !roundNo || Number(a.round_no) === roundNo; });
  var rows = attempts.map(function (a) {
    var ev = events.filter(function (e) { return String(e.attempt_id || '') === String(a.attempt_id); });
    var awayCount = ev.filter(function (e) { return e.event_type === 'PAGE_HIDDEN'; }).length;
    var awayMs = ev.filter(function (e) { return e.event_type === 'PAGE_VISIBLE'; }).reduce(function (sum, e) { return sum + Math.max(0, Number(e.duration_ms || 0)); }, 0);
    var offlineCount = ev.filter(function (e) { return e.event_type === 'NETWORK_OFFLINE'; }).length;
    var replaced = ev.some(function (e) { return e.event_type === 'SESSION_REPLACED_LOGIN'; });
    var duplicateAttempt = ev.some(function (e) { return e.event_type === 'DUPLICATE_ATTEMPT_CANCELLED'; });
    var risk = (awayCount >= 3 || awayMs >= 90000 || offlineCount >= 3) ? 'REVIEW_REQUIRED' : ((awayCount || awayMs || offlineCount || replaced || duplicateAttempt) ? 'NOTICE' : 'NORMAL');
    return {
      attemptId: a.attempt_id, participantId: a.participant_id, fullName: names[a.participant_id] || 'Khong ro', roundNo: Number(a.round_no),
      attemptStatus: a.status, startedAt: a.started_at, submittedAt: a.submitted_at || '', tabAwayCount: awayCount,
      tabAwaySeconds: Math.round(awayMs / 1000), offlineCount: offlineCount, eventCount: ev.length, riskLevel: risk,
      reviewStatus: a.security_review_status || 'NEW', reviewNote: a.security_review_note || '', suspiciousFlags: a.suspicious_flags || ''
    };
  }).filter(function (x) { return x.eventCount > 0 || x.attemptStatus === 'CANCELLED_RELOGIN' || x.attemptStatus === 'IN_PROGRESS' || !!x.suspiciousFlags; });
  rows.sort(function (a, b) {
    var order = { REVIEW_REQUIRED: 0, NOTICE: 1, NORMAL: 2 };
    return order[a.riskLevel] - order[b.riskLevel] || String(b.startedAt).localeCompare(String(a.startedAt));
  });
  return {
    total: rows.length,
    reviewRequired: rows.filter(function (x) { return x.riskLevel === 'REVIEW_REQUIRED' && x.reviewStatus !== 'REVIEWED_NO_ISSUE'; }).length,
    notices: rows.filter(function (x) { return x.riskLevel === 'NOTICE'; }).length,
    tabAwayEvents: events.filter(function (e) { return e.event_type === 'PAGE_HIDDEN' && (!roundNo || Number(e.round_no) === roundNo); }).length,
    offlineEvents: events.filter(function (e) { return e.event_type === 'NETWORK_OFFLINE' && (!roundNo || Number(e.round_no) === roundNo); }).length,
    rows: rows.slice(0, 300)
  };
}

/** BTC ghi ket qua xem xet; khong co trang thai tu dong ket luan vi pham. */
function adminReviewExamAttempt(token, attemptId, reviewStatus, note) {
  var session = requireAdmin_(token);
  reviewStatus = String(reviewStatus || '');
  note = cleanText_(note, 500);
  if (['REVIEWED_NO_ISSUE', 'REQUIRES_FOLLOW_UP'].indexOf(reviewStatus) < 0) throw new Error('Trang thai xem xet khong hop le.');
  if (note.length < 5) throw new Error('Vui long ghi chu ly do xem xet it nhat 5 ky tu.');
  var lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    var a = findById_('Attempts', 'attempt_id', attemptId);
    if (!a) throw new Error('Khong tim thay luot thi.');
    updateById_('Attempts', 'attempt_id', attemptId, {
      security_review_status: reviewStatus, security_review_note: note,
      security_reviewed_by: session.id || 'ADMIN', security_reviewed_at: nowIso_()
    });
    audit_('ADMIN', 'REVIEW_EXAM_SECURITY', 'ATTEMPT', attemptId, reviewStatus + ' · ' + note);
    return { ok: true, reviewStatus: reviewStatus, reviewedAt: nowIso_() };
  } finally { lock.releaseLock(); }
}

function adminGetPredictionStats(token, roundNo) {
  requireAdmin_(token);
  roundNo = Number(roundNo);
  var round = findById_('Rounds', 'round_no', String(roundNo));
  var predictions = readRows_('Predictions').filter(function (p) { return Number(p.round_no) === roundNo && bool_(p.locked) && String(p.predicted_perfect_count) !== ''; });
  var attempts = readRows_('Attempts').filter(function (a) { return Number(a.round_no) === roundNo && a.status === 'SUBMITTED'; });
  var actual = attempts.filter(function (a) { return Number(a.score) === 100; }).length;
  var histogram = {};
  predictions.forEach(function (p) { var n = String(Number(p.predicted_perfect_count)); histogram[n] = (histogram[n] || 0) + 1; });
  return { roundNo: roundNo, questionCount: getRoundQuestionCount_(round), predictionCount: predictions.length, actualPerfectCount: actual, exactPredictions: predictions.filter(function (p) { return Number(p.predicted_perfect_count) === actual; }).length, histogram: histogram, predictions: predictions.map(function (p) { return { participantId: p.participant_id, predicted: Number(p.predicted_perfect_count), updatedAt: p.updated_at, locked: bool_(p.locked) }; }), predictionOpen: round ? bool_(round.prediction_open) : false };
}

function adminGetAuditLogs(token, limit) {
  requireAdmin_(token);
  var rows = readRows_('AuditLogs');
  rows.reverse();
  return rows.slice(0, Math.min(Number(limit) || 100, 300));
}

function adminExportDatabase(token) {
  requireAdmin_(token);
  var out = {};
  Object.keys(SCHEMAS).forEach(function (name) { out[name] = readRows_(name); });
  out.exportedAt = nowIso_();
  out.version = APP.VERSION;
  audit_('ADMIN', 'EXPORT_DATABASE', 'DATABASE', 'ALL', 'Xuat ban sao JSON.');
  return out;
}

/** Lay de cho thi sinh; dap an dung khong bao gio gui ve trinh duyet. */
function startRound(participantToken, roundNo) {
  var participantContext = requireParticipantSession_(participantToken);
  var participantId = participantContext.id;
  roundNo = Number(roundNo);
  if (!Number.isInteger(roundNo) || roundNo < 1 || roundNo > 4) throw new Error('Ma vong thi khong hop le.');
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    // Re-check the participant token after acquiring the lock. A login on a
    // second device may have replaced it while this request was waiting.
    participantContext = requireParticipantSession_(participantToken);
    participantId = participantContext.id;
    var round = findById_('Rounds', 'round_no', String(roundNo));
    if (!round || round.status !== 'OPEN') throw new Error('Vong thi hien chua mo.');

    var allAttempts = readRows_('Attempts').filter(function (a) { return a.participant_id === participantId; });
    var submittedThisRound = allAttempts.some(function (a) { return Number(a.round_no) === roundNo && a.status === 'SUBMITTED'; });
    if (submittedThisRound) throw new Error('Ban da hoan thanh vong thi nay. Khong the thi lai.');

    var activeAnyRound = allAttempts.filter(function (a) { return a.status === 'IN_PROGRESS'; })
      .sort(function (a, b) { return new Date(b.started_at).getTime() - new Date(a.started_at).getTime(); });

    // Every unfinished attempt from an older login version is cancelled. Its
    // answers and unlocked prediction draft are erased; no draft is restored.
    activeAnyRound.filter(function (a) {
      return Number(a.session_version || 0) !== Number(participantContext.version);
    }).forEach(function (a) {
      cancelAttemptForNewSession_(a, participantId, 'Phien dang lam cu bi huy vi ma phien dang nhap khong con la phien hien tai.');
    });

    // A single session must also have only one active attempt. Keep the newest
    // current-session attempt; cancel accidental parallel attempts.
    var currentActive = activeAnyRound.filter(function (a) {
      return Number(a.session_version || 0) === Number(participantContext.version);
    });
    var active = currentActive.length ? currentActive[0] : null;
    currentActive.slice(1).forEach(function (a) {
      cancelAttemptForNewSession_(a, participantId, 'Huy luot thi song song trung phien; chi giu mot luot thi hoat dong.', 'DUPLICATE_ATTEMPT_CANCELLED');
    });

    if (active) {
      if (Number(active.round_no) !== roundNo) throw new Error('Ban dang co mot luot thi khac chua ket thuc. Hay hoan thanh luot do truoc khi vao vong nay.');
      if (Date.now() > new Date(active.deadline_at).getTime() + 30000) {
        updateById_('Attempts', 'attempt_id', active.attempt_id, { status: 'EXPIRED', suspicious_flags: appendFlag_(active.suspicious_flags, 'DEADLINE_PASSED') });
        writeExamEvent_(participantId, active.attempt_id, Number(active.round_no), 'ATTEMPT_EXPIRED', 0, 'Het thoi gian lam bai.', 'NEW');
        throw new Error('Thoi gian lam bai da ket thuc. Luot thi da duoc khoa.');
      }
      return buildAttemptPayload_(active);
    }

    // A saved active attempt in the same session may be restored above. A new attempt
    // can only start inside the published start/end window and must have its full
    // configured duration available before the round close time.
    var roundStartMs = new Date(round.scheduled_at).getTime();
    var roundEndMs = new Date(round.end_at || '').getTime();
    var nowMs = Date.now();
    var durationMs = Number(round.duration_seconds || 0) * 1000;
    if (!isFinite(roundStartMs) || !isFinite(roundEndMs) || roundEndMs <= roundStartMs) {
      throw new Error('Ban To chuc chua cau hinh khung gio bat dau va ket thuc hop le cho vong thi nay.');
    }
    if (nowMs < roundStartMs) throw new Error('Vong thi chua den gio bat dau: ' + formatDateTimeForMessage_(round.scheduled_at) + '.');
    if (nowMs >= roundEndMs) throw new Error('Vong thi da het thoi gian nhan luot thi moi: ' + formatDateTimeForMessage_(round.end_at) + '.');
    if (nowMs + durationMs > roundEndMs) throw new Error('Khong du thoi gian de hoan thanh tron thoi luong ' + Math.round(durationMs / 60000) + ' phut truoc gio ket thuc vong. Vui long vao som hon.');

    // Re-read after cancelling stale/duplicate attempts so the latest status
    // is used when deciding whether this participant may start from question 1.
    allAttempts = readRows_('Attempts').filter(function (a) { return a.participant_id === participantId; });
    var roundAttempts = allAttempts.filter(function (a) { return Number(a.round_no) === roundNo; })
      .sort(function (a, b) { return new Date(b.started_at).getTime() - new Date(a.started_at).getTime(); });
    var latest = roundAttempts[0];
    if (latest && latest.status === 'EXPIRED') throw new Error('Luot thi truoc da het thoi gian. Ban khong the tu mo mot luot moi; vui long lien he Ban To chuc.');
    if (latest && latest.status !== 'CANCELLED_RELOGIN' && latest.status !== 'CANCELLED_SESSION_REPLACED') {
      throw new Error('Vong thi da co luot thi truoc do khong the tiep tuc. Vui long lien he Ban To chuc neu can ho tro.');
    }

    var questionCount = getRoundQuestionCount_(round);
    var bank = readRows_('Questions').filter(function (q) { return Number(q.round_no) === roundNo && q.status === 'APPROVED' && !bool_(q.is_spare); });
    if (bank.length < questionCount) throw new Error('Ngan hang cau hoi can ' + questionCount + ' cau chinh thuc da duyet; hien co ' + bank.length + ' cau.');
    bank = shuffle_(bank).slice(0, questionCount);
    var optionOrders = bank.map(function () { return shuffle_([0, 1, 2, 3]); });
    var start = new Date();
    var deadline = new Date(start.getTime() + Number(round.duration_seconds) * 1000);
    var attempt = {
      attempt_id: 'AT-' + Utilities.getUuid().replace(/-/g, '').substring(0, 14).toUpperCase(),
      participant_id: participantId, round_no: roundNo,
      question_ids_json: JSON.stringify(bank.map(function (q) { return q.question_id; })),
      option_orders_json: JSON.stringify(optionOrders), started_at: start.toISOString(), deadline_at: deadline.toISOString(),
      submitted_at: '', status: 'IN_PROGRESS', answers_json: JSON.stringify(Array(questionCount).fill(null)), score: 0, correct_count: 0, application_correct_count: 0, time_taken_seconds: 0, suspicious_flags: '', answers_updated_at: nowIso_(), answers_revision: 0, last_seen_at: nowIso_(),
      session_version: Number(participantContext.version), security_review_status: 'NEW', security_review_note: '', security_reviewed_by: '', security_reviewed_at: ''
    };
    appendObject_('Attempts', attempt);
    writeExamEvent_(participantId, attempt.attempt_id, roundNo, 'ATTEMPT_STARTED', 0, 'Bat dau luot thi moi voi session version ' + participantContext.version + '.', 'NEW');
    audit_(participantId, 'START_ROUND', 'ATTEMPT', attempt.attempt_id, 'Bat dau vong ' + roundNo + '.');
    return buildAttemptPayload_(attempt);
  } finally {
    lock.releaseLock();
  }
}
/** Luu tu dong toan bo lua chon theo so cau cua luot thi; revision bo qua goi cu den tre va tranh ghi de du lieu moi hon. */
function saveAttemptAnswers(participantToken, attemptId, selectedPositions, clientRevision) {
  var participantContext = requireParticipantSession_(participantToken);
  var participantId = participantContext.id;
  if (!Array.isArray(selectedPositions)) throw new Error('Du lieu dap an khong hop le.');
  var clean = selectedPositions.map(function (value) {
    if (value === null || value === '' || value === undefined) return null;
    var n = Number(value);
    if (!Number.isInteger(n) || [0, 1, 2, 3].indexOf(n) < 0) throw new Error('Co lua chon dap an khong hop le.');
    return n;
  });
  clientRevision = Number(clientRevision);
  if (!Number.isSafeInteger(clientRevision) || clientRevision < 1 || clientRevision > 1000000000) throw new Error('Ma phien ban luu dap an khong hop le.');
  var lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    var a = findById_('Attempts', 'attempt_id', attemptId);
    if (!a || a.participant_id !== participantId) throw new Error('Khong tim thay luot thi cua ban.');
    assertAttemptSession_(a, participantContext);
    var expectedCount = JSON.parse(a.question_ids_json || '[]').length;
    if (!expectedCount || clean.length !== expectedCount) throw new Error('So luong dap an khong khop voi de thi.');
    if (a.status !== 'IN_PROGRESS') throw new Error('Luot thi khong con mo de luu dap an.');
    var round = findById_('Rounds', 'round_no', String(a.round_no));
    if (!round || round.status !== 'OPEN') throw new Error('Vong thi da dong; khong the luu dap an.');
    var now = Date.now();
    var deadline = new Date(a.deadline_at).getTime();
    if (now > deadline + 30000) {
      updateById_('Attempts', 'attempt_id', attemptId, { status: 'EXPIRED', suspicious_flags: 'AUTOSAVE_AFTER_DEADLINE' });
      throw new Error('Da het thoi gian lam bai. He thong da khoa luot thi.');
    }
    var serverRevision = Number(a.answers_revision || 0);
    if (clientRevision <= serverRevision) {
      return { ok: true, ignored: true, revision: serverRevision, savedAt: a.answers_updated_at || '', answers: parseAnswers_(a.answers_json, expectedCount) };
    }
    var savedAt = nowIso_();
    updateById_('Attempts', 'attempt_id', attemptId, {
      answers_json: JSON.stringify(clean), answers_updated_at: savedAt,
      answers_revision: clientRevision, last_seen_at: savedAt
    });
    writeExamEvent_(participantId, attemptId, Number(a.round_no), 'ANSWERS_SYNCED', 0, 'Dong bo revision ' + clientRevision + '; so cau da chon ' + clean.filter(function (v) { return v !== null; }).length + '/' + expectedCount + '.', 'NEW');
    return { ok: true, revision: clientRevision, savedAt: savedAt, answers: clean };
  } finally { lock.releaseLock(); }
}

/** Tim luot thi dang lam trong cung mot phien dang nhap sau khi tai lai trang. Phien dang nhap moi khac se khong duoc khoi phuc. */
function restoreActiveAttempt(participantToken) {
  var lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    var context = requireParticipantSession_(participantToken);
    var allParticipantAttempts = readRows_('Attempts').filter(function (a) { return a.participant_id === context.id; });
    var rows = allParticipantAttempts.filter(function (a) { return a.status === 'IN_PROGRESS'; });
    if (!rows.length) {
      var recentAutoSubmitted = allParticipantAttempts.filter(function (a) {
        var submittedMs = new Date(a.submitted_at || '').getTime();
        return a.status === 'SUBMITTED' && /^AUTO_TIMEOUT/.test(String(a.submission_source || '')) && isFinite(submittedMs) && Date.now() - submittedMs <= 24 * 60 * 60 * 1000;
      }).sort(function (a, b) { return new Date(b.submitted_at).getTime() - new Date(a.submitted_at).getTime(); })[0];
      if (recentAutoSubmitted) return { active: false, submitted: true, result: { ok: true, submitted: true, autoSubmitted: true, receiptCode: recentAutoSubmitted.receipt_code || '', score: Number(recentAutoSubmitted.score || 0), correctCount: Number(recentAutoSubmitted.correct_count || 0), questionCount: JSON.parse(recentAutoSubmitted.question_ids_json || '[]').length, predictedCount: '', submittedAt: recentAutoSubmitted.submitted_at || '', timeTakenSeconds: Number(recentAutoSubmitted.time_taken_seconds || 0), roundNo: Number(recentAutoSubmitted.round_no) }, message: 'Máy chủ đã tự nộp bài khi hết giờ. Đây là kết quả gần nhất trong 24 giờ qua.' };
      return { active: false, message: 'Khong co luot thi dang lam.' };
    }
    rows.sort(function (a, b) { return new Date(b.started_at).getTime() - new Date(a.started_at).getTime(); });
    var current = rows.filter(function (a) { return Number(a.session_version || 0) === Number(context.version); });
    rows.filter(function (a) { return Number(a.session_version || 0) !== Number(context.version); }).forEach(function (a) {
      cancelAttemptForNewSession_(a, context.id, 'Huy luot cu khi phat hien phien dang nhap khong con hien hanh.');
    });
    if (!current.length) return { active: false, cancelled: true, message: 'Luot thi cu da bi huy do dang nhap tren phien moi. Ban phai bat dau lai tu cau 1.' };
    // Keep one active attempt only. Any parallel attempt created in the same
    // participant session is cancelled to prevent multi-tab/multi-round activity.
    current.slice(1).forEach(function (a) {
      cancelAttemptForNewSession_(a, context.id, 'Huy luot thi song song trung phien.', 'DUPLICATE_ATTEMPT_CANCELLED');
    });
    var a = current[0];
    var round = findById_('Rounds', 'round_no', String(a.round_no));
    if (!round || round.status !== 'OPEN') {
      updateById_('Attempts', 'attempt_id', a.attempt_id, { status: 'EXPIRED', suspicious_flags: appendFlag_(a.suspicious_flags, 'ROUND_NOT_OPEN_DURING_RESTORE') });
      writeExamEvent_(context.id, a.attempt_id, Number(a.round_no), 'ATTEMPT_EXPIRED', 0, 'Vong thi da dong truoc khi khoi phuc.', 'NEW');
      return { active: false, expired: true, message: 'Vong thi da dong; khong the khoi phuc luot thi.' };
    }
    if (Date.now() >= new Date(a.deadline_at).getTime()) {
      var autoResult = autoSubmitAttemptOnServer_(a, 'AUTO_TIMEOUT_RESTORE');
      return { active: false, submitted: true, result: autoResult, message: 'Máy chủ đã tự nộp bài theo các đáp án đã lưu trước khi hết giờ.' };
    }
    return Object.assign({ active: true }, buildAttemptPayload_(a));
  } finally { lock.releaseLock(); }
}
function createSubmissionReceipt_(attempt, submittedAt) {
  var seed = String(attempt.attempt_id) + '|' + String(submittedAt) + '|' + String(attempt.participant_id);
  var digest = secretHash_(seed, 'exam-receipt').replace(/[^A-Za-z0-9]/g, '').toUpperCase();
  return 'BL' + String(APP.VERSION).replace(/\D/g, '').substring(0, 3) + '-R' + Number(attempt.round_no) + '-' + digest.substring(0, 8);
}
function autoSubmitAttemptOnServer_(attempt, reason) {
  if (!attempt) throw new Error('Không tìm thấy lượt thi.');
  if (attempt.status === 'SUBMITTED') return { ok: true, alreadySubmitted: true, receiptCode: attempt.receipt_code || '', score: Number(attempt.score || 0), correctCount: Number(attempt.correct_count || 0), questionCount: JSON.parse(attempt.question_ids_json || '[]').length, submittedAt: attempt.submitted_at || '', roundNo: Number(attempt.round_no) };
  if (attempt.status !== 'IN_PROGRESS') throw new Error('Lượt thi không còn ở trạng thái có thể tự nộp.');
  var now = new Date(), deadline = new Date(attempt.deadline_at), start = new Date(attempt.started_at);
  if (now.getTime() < deadline.getTime()) throw new Error('Chưa đến hạn tự động nộp bài.');
  var ids = JSON.parse(attempt.question_ids_json || '[]'), answers = parseAnswers_(attempt.answers_json, ids.length), orders = JSON.parse(attempt.option_orders_json || '[]');
  var byId = {}; readRows_('Questions').forEach(function (q) { byId[q.question_id] = q; });
  var correct = 0, applicationCorrect = 0;
  for (var i = 0; i < ids.length; i++) {
    var question = byId[ids[i]], pos = answers[i];
    if (!question) throw new Error('Không tìm thấy câu hỏi đã đóng băng trong lượt thi.');
    if (pos !== null && orders[i] && Number(orders[i][pos]) + 1 === Number(question.correct_option)) { correct++; if (question.difficulty === 'APPLICATION') applicationCorrect++; }
  }
  var pred = readRows_('Predictions').filter(function (p) { return p.participant_id === attempt.participant_id && Number(p.round_no) === Number(attempt.round_no); })[0];
  var predicted = null;
  if (pred && String(pred.predicted_perfect_count) !== '') predicted = Number(pred.predicted_perfect_count);
  if (pred && !bool_(pred.locked)) updateById_('Predictions', 'prediction_id', pred.prediction_id, { locked: true, updated_at: now.toISOString() });
  var elapsed = Math.max(0, Math.floor((Math.min(now.getTime(), deadline.getTime()) - start.getTime()) / 1000));
  var score = correct === ids.length ? 100 : Math.round(correct * 10000 / Math.max(1, ids.length)) / 100;
  var receipt = attempt.receipt_code || createSubmissionReceipt_(attempt, now.toISOString());
  updateById_('Attempts', 'attempt_id', attempt.attempt_id, {
    submitted_at: now.toISOString(), status: 'SUBMITTED', answers_updated_at: now.toISOString(),
    answers_revision: Number(attempt.answers_revision || 0) + 1, last_seen_at: now.toISOString(),
    score: score, correct_count: correct, application_correct_count: applicationCorrect,
    time_taken_seconds: elapsed, suspicious_flags: appendFlag_(attempt.suspicious_flags, 'AUTO_SUBMITTED_BY_SERVER'),
    receipt_code: receipt, submission_source: String(reason || 'AUTO_TIMEOUT')
  });
  writeExamEvent_(attempt.participant_id, attempt.attempt_id, Number(attempt.round_no), 'ATTEMPT_SUBMITTED', 0, 'Máy chủ tự nộp khi hết hạn; ' + correct + '/' + ids.length + ' câu; ' + String(reason || 'AUTO_TIMEOUT') + '.', 'NEW');
  audit_(attempt.participant_id, 'AUTO_SUBMIT_ROUND', 'ATTEMPT', attempt.attempt_id, 'Máy chủ tự nộp Vòng ' + attempt.round_no + '; ' + correct + '/' + ids.length + '; biên nhận ' + receipt + '.');
  return { ok: true, submitted: true, autoSubmitted: true, receiptCode: receipt, score: score, correctCount: correct, questionCount: ids.length, predictedCount: predicted, submittedAt: now.toISOString(), timeTakenSeconds: elapsed, roundNo: Number(attempt.round_no) };
}

function submitRound(participantToken, attemptId, selectedPositions, predictedCount, autoSubmit) {
  var participantContext = requireParticipantSession_(participantToken);
  var participantId = participantContext.id;
  if (!Array.isArray(selectedPositions)) throw new Error('Du lieu bai thi khong hop le.');
  var requestedAutoSubmit = autoSubmit === true;
  autoSubmit = false;
  if (predictedCount === '' || predictedCount === undefined) predictedCount = null;
  if (predictedCount !== null) {
    predictedCount = Number(predictedCount);
    if (!Number.isInteger(predictedCount) || predictedCount < 0 || predictedCount > 9999) throw new Error('Du doan phai la so nguyen khong am.');
  }
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    var a = findById_('Attempts', 'attempt_id', attemptId);
    if (!a || a.participant_id !== participantId) throw new Error('Khong tim thay luot thi.');
    assertAttemptSession_(a, participantContext);
    if (a.status === 'SUBMITTED') return { ok: true, alreadySubmitted: true, receiptCode: a.receipt_code || '', score: Number(a.score || 0), correctCount: Number(a.correct_count || 0), questionCount: JSON.parse(a.question_ids_json || '[]').length, submittedAt: a.submitted_at || '', roundNo: Number(a.round_no) };
    if (a.status !== 'IN_PROGRESS') throw new Error('Bai thi da duoc nop hoac khong con hop le.');
    if (requestedAutoSubmit && Date.now() >= new Date(a.deadline_at).getTime()) return autoSubmitAttemptOnServer_(a, 'AUTO_TIMEOUT_CLIENT_REQUEST');
    var ids = JSON.parse(a.question_ids_json || '[]');
    var expectedCount = ids.length;
    if (!expectedCount || selectedPositions.length !== expectedCount) throw new Error('So luong dap an khong khop voi de thi.');
    var round = findById_('Rounds', 'round_no', String(a.round_no));
    if (!round || round.status !== 'OPEN') throw new Error('Vong thi da dong; khong the nop bai.');
    var deadline = new Date(a.deadline_at);
    var serverNowMs = Date.now();
    if (requestedAutoSubmit && serverNowMs < deadline.getTime()) throw new Error('Chi he thong moi duoc tu nop bai khi thoi han may chu da ket thuc.');
    autoSubmit = requestedAutoSubmit && serverNowMs >= deadline.getTime();
    // Grade only the answer snapshot already persisted by saveAttemptAnswers; never trust the final client payload as the answer source.
    var cleanAnswers = parseAnswers_(a.answers_json, expectedCount);
    if (!autoSubmit) {
      if (cleanAnswers.some(function (value) { return value === null; })) throw new Error('Ban phai tra loi day du cac cau kien thuc truoc khi nop bai thu cong.');
      var clientAnswers = selectedPositions.map(function (value) {
        if (value === null || value === '' || value === undefined) return null;
        var n = Number(value);
        if (!Number.isInteger(n) || [0, 1, 2, 3].indexOf(n) < 0) throw new Error('Co dap an khong hop le.');
        return n;
      });
      if (JSON.stringify(clientAnswers) !== JSON.stringify(cleanAnswers)) throw new Error('Mot so dap an chua duoc dong bo len may chu. Hay thu dong bo lai truoc khi nop.');
    }
    if (!autoSubmit && predictedCount === null) throw new Error('Ban can hoan thanh cau du doan truoc khi nop bai.');
    if (predictedCount !== null) {
      var eligibleCount = getActiveParticipantCount_();
      if (predictedCount > eligibleCount) throw new Error('So nguoi du doan khong duoc lon hon so thi sinh da duoc duyet (' + eligibleCount + ').');
    }
    var orders = JSON.parse(a.option_orders_json);
    var questions = readRows_('Questions');
    var byId = {};
    questions.forEach(function (q) { byId[q.question_id] = q; });
    var correct = 0;
    var applicationCorrect = 0;
    for (var i = 0; i < expectedCount; i++) {
      var pos = cleanAnswers[i];
      var question = byId[ids[i]];
      if (!question) throw new Error('Du lieu cau hoi cua luot thi khong day du.');
      if (pos !== null && Number(orders[i][pos]) + 1 === Number(question.correct_option)) {
        correct++;
        if (question.difficulty === 'APPLICATION') applicationCorrect++;
      }
    }
    var submitted = new Date();
    var start = new Date(a.started_at);
    if (!autoSubmit && submitted.getTime() > deadline.getTime() + 30000) throw new Error('Đã quá hạn nộp bài. Liên hệ Ban Tổ chức nếu có sự cố kỹ thuật.');
    var elapsed = Math.max(0, Math.floor((submitted.getTime() - start.getTime()) / 1000));
    var flags = '';
    if (submitted.getTime() > deadline.getTime()) flags = 'SUBMITTED_WITHIN_30S_GRACE';
    if (autoSubmit) flags = appendFlag_(flags, 'AUTO_SUBMITTED_BY_CLIENT_TRIGGER');

    // Save and lock the prediction in the same server transaction as the submission.
    var existingPrediction = readRows_('Predictions').filter(function (p) { return p.participant_id === participantId && Number(p.round_no) === Number(a.round_no); })[0];
    // If time expires after the participant has already synced a prediction draft,
    // preserve that draft and lock it with the automatic submission.
    if (predictedCount === null && autoSubmit && existingPrediction && !bool_(existingPrediction.locked) && String(existingPrediction.predicted_perfect_count) !== '') {
      predictedCount = Number(existingPrediction.predicted_perfect_count);
    }
    if (predictedCount !== null) {
      if (existingPrediction && bool_(existingPrediction.locked)) throw new Error('Du doan cua vong nay da bi khoa.');
      if (existingPrediction) {
        updateById_('Predictions', 'prediction_id', existingPrediction.prediction_id, { predicted_perfect_count: predictedCount, updated_at: nowIso_(), locked: true });
      } else {
        appendObject_('Predictions', { prediction_id: 'PD-' + Utilities.getUuid().replace(/-/g, '').substring(0, 12).toUpperCase(), participant_id: participantId, round_no: Number(a.round_no), predicted_perfect_count: predictedCount, created_at: nowIso_(), updated_at: nowIso_(), locked: true });
      }
    } else if (existingPrediction && !bool_(existingPrediction.locked) && String(existingPrediction.predicted_perfect_count) !== '') {
      updateById_('Predictions', 'prediction_id', existingPrediction.prediction_id, { locked: true, updated_at: nowIso_() });
    }

    var score = correct === expectedCount ? 100 : Math.round((correct * 10000 / expectedCount)) / 100;
    updateById_('Attempts', 'attempt_id', attemptId, {
      submitted_at: submitted.toISOString(), status: 'SUBMITTED', answers_json: JSON.stringify(cleanAnswers),
      answers_updated_at: submitted.toISOString(), answers_revision: Number(a.answers_revision || 0) + 1, last_seen_at: submitted.toISOString(),
      score: score, correct_count: correct, application_correct_count: applicationCorrect, time_taken_seconds: elapsed, suspicious_flags: flags,
      receipt_code: a.receipt_code || createSubmissionReceipt_(a, submitted.toISOString()), submission_source: autoSubmit ? 'AUTO_TIMEOUT_CLIENT_TRIGGER' : 'PARTICIPANT_SUBMIT'
    });
    writeExamEvent_(participantId, attemptId, Number(a.round_no), 'ATTEMPT_SUBMITTED', 0, 'Nop bai ' + correct + '/' + expectedCount + '; du doan ' + (predictedCount === null ? 'khong co' : predictedCount) + '.', 'NEW');
    audit_(participantId, 'SUBMIT_ROUND', 'ATTEMPT', attemptId, 'Vong ' + a.round_no + ' · ' + correct + '/' + expectedCount + ' · ' + score + ' diem · du doan ' + (predictedCount === null ? 'khong co' : predictedCount) + '.');
    return { ok: true, submitted: true, score: score, correctCount: correct, questionCount: expectedCount, predictedCount: predictedCount, predictionSaved: predictedCount !== null || !!existingPrediction, submittedAt: submitted.toISOString(), timeTakenSeconds: elapsed, roundNo: Number(a.round_no), receiptCode: a.receipt_code || createSubmissionReceipt_(a, submitted.toISOString()) };
  } finally {
    lock.releaseLock();
  }
}

/** Luu ban nhap du doan khi luot thi con mo; submitRound se ghi va khoa du doan cung giao dich nop bai. */
function savePrediction(participantToken, attemptId, predictedCount) {
  var participantContext = requireParticipantSession_(participantToken);
  var participantId = participantContext.id;
  var clearing = predictedCount === null || predictedCount === '' || predictedCount === undefined;
  if (!clearing) {
    predictedCount = Number(predictedCount);
    if (!Number.isInteger(predictedCount) || predictedCount < 0 || predictedCount > 9999) throw new Error('Du doan phai la so nguyen khong am.');
  }
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    var attempt = findById_('Attempts', 'attempt_id', attemptId);
    if (!attempt || attempt.participant_id !== participantId) throw new Error('Khong tim thay luot thi.');
    assertAttemptSession_(attempt, participantContext);
    if (attempt.status !== 'IN_PROGRESS') throw new Error('Chi duoc sua du doan truoc khi nop bai.');
    var attemptQuestionCount = JSON.parse(attempt.question_ids_json || '[]').length;
    var savedKnowledgeAnswers = parseAnswers_(attempt.answers_json, attemptQuestionCount);
    if (savedKnowledgeAnswers.some(function (value) { return value === null; })) throw new Error('Hay dong bo va tra loi du cac cau kien thuc truoc khi nhap cau du doan.');
    var round = findById_('Rounds', 'round_no', String(attempt.round_no));
    if (!round || round.status !== 'OPEN' || !bool_(round.prediction_open)) throw new Error('Vong thi da dong du doan.');
    if (Date.now() > new Date(attempt.deadline_at).getTime() + 30000) throw new Error('Da het thoi gian lam bai.');
    if (!clearing) {
      var eligibleCount = getActiveParticipantCount_();
      if (predictedCount > eligibleCount) throw new Error('So nguoi du doan khong duoc lon hon so thi sinh da duoc duyet (' + eligibleCount + ').');
    }
    var existing = readRows_('Predictions').filter(function (p) { return p.participant_id === participantId && Number(p.round_no) === Number(attempt.round_no); })[0];
    if (existing && bool_(existing.locked)) throw new Error('Du doan da bi khoa.');
    if (clearing) {
      if (existing) updateById_('Predictions', 'prediction_id', existing.prediction_id, { predicted_perfect_count: '', updated_at: nowIso_() });
      return { ok: true, cleared: true, savedAt: nowIso_() };
    }
    if (existing) updateById_('Predictions', 'prediction_id', existing.prediction_id, { predicted_perfect_count: predictedCount, updated_at: nowIso_() });
    else appendObject_('Predictions', { prediction_id: 'PD-' + Utilities.getUuid().replace(/-/g, '').substring(0, 12).toUpperCase(), participant_id: participantId, round_no: Number(attempt.round_no), predicted_perfect_count: predictedCount, created_at: nowIso_(), updated_at: nowIso_(), locked: false });
    writeExamEvent_(participantId, attemptId, Number(attempt.round_no), 'PREDICTION_SYNCED', 0, 'Da dong bo ban nhap du doan.', 'NEW');
    audit_(participantId, 'SAVE_PREDICTION_DRAFT', 'PREDICTION', String(attempt.round_no), 'Luu du doan nhap: ' + predictedCount + '.');
    return { ok: true, attemptId: attemptId, roundNo: Number(attempt.round_no), predictedCount: predictedCount, savedAt: nowIso_() };
  } finally { lock.releaseLock(); }
}

/** Kiem tra phien va luot thi dang hoat dong; duoc goi dinh ky tu phong thi. */
function checkExamSession(participantToken, attemptId) {
  var context = requireParticipantSession_(participantToken);
  var a = findById_('Attempts', 'attempt_id', attemptId);
  if (!a || a.participant_id !== context.id) throw new Error('Khong tim thay luot thi hien tai.');
  assertAttemptSession_(a, context);
  if (a.status === 'SUBMITTED') return { ok: true, submitted: true, result: { ok: true, submitted: true, receiptCode: a.receipt_code || '', score: Number(a.score || 0), correctCount: Number(a.correct_count || 0), questionCount: JSON.parse(a.question_ids_json || '[]').length, submittedAt: a.submitted_at || '', roundNo: Number(a.round_no) } };
  if (a.status !== 'IN_PROGRESS') throw new Error('Luot thi da bi huy hoac khong con hoat dong. Hay dang nhap lai va bat dau tu cau 1.');
  var round = findById_('Rounds', 'round_no', String(a.round_no));
  if (Date.now() >= new Date(a.deadline_at).getTime()) {
    var lock = LockService.getScriptLock(); lock.waitLock(20000);
    try { a = findById_('Attempts', 'attempt_id', attemptId); if (a && a.status === 'IN_PROGRESS') return { ok: true, submitted: true, result: autoSubmitAttemptOnServer_(a, 'AUTO_TIMEOUT_SESSION_CHECK') }; }
    finally { lock.releaseLock(); }
  }
  if (!round || round.status !== 'OPEN') throw new Error('Vong thi da dong.');
  updateById_('Attempts', 'attempt_id', attemptId, { last_seen_at: nowIso_() });
  return { ok: true, attemptId: attemptId, deadlineAt: a.deadline_at, serverNow: nowIso_() };
}

/** Ghi su kien phong thi: an/hien tab va mat/co ket noi. Day la dau hieu ky thuat, khong phai bang chung tu dong cua gian lan. */
function recordExamEvent(participantToken, attemptId, clientEventId, eventType, durationMs) {
  var context = requireParticipantSession_(participantToken);
  eventType = String(eventType || '');
  var allowed = ['PAGE_HIDDEN', 'PAGE_VISIBLE', 'NETWORK_OFFLINE', 'NETWORK_ONLINE'];
  if (allowed.indexOf(eventType) < 0) throw new Error('Loai su kien khong duoc phep.');
  clientEventId = String(clientEventId || '').replace(/[^A-Za-z0-9_-]/g, '').substring(0, 80);
  if (!clientEventId) throw new Error('Thieu ma su kien.');
  durationMs = Number(durationMs || 0);
  if (!Number.isFinite(durationMs) || durationMs < 0 || durationMs > 3600000) throw new Error('Thoi luong su kien khong hop le.');
  var cache = CacheService.getScriptCache();
  var dedupeKey = 'EXAM_EVENT:' + secretHash_(clientEventId, 'exam-event');
  if (cache.get(dedupeKey)) return { ok: true, duplicate: true };
  var lock = LockService.getScriptLock();
  lock.waitLock(15000);
  try {
    if (cache.get(dedupeKey)) return { ok: true, duplicate: true };
    var a = findById_('Attempts', 'attempt_id', attemptId);
    if (!a || a.participant_id !== context.id) throw new Error('Khong tim thay luot thi cua ban.');
    assertAttemptSession_(a, context);
    if (a.status !== 'IN_PROGRESS') throw new Error('Luot thi da bi huy hoac da ket thuc.');
    if (Date.now() > new Date(a.deadline_at).getTime() + 30000) throw new Error('Luot thi da het thoi gian.');
    var count = readRows_('ExamEvents').filter(function (e) { return e.attempt_id === attemptId; }).length;
    if (count >= 300) throw new Error('Luat thi da dat gioi han nhat ky su kien.');
    var detail = eventType === 'PAGE_HIDDEN' ? 'Trang thi chuyen sang trang thai an.' :
      eventType === 'PAGE_VISIBLE' ? 'Trang thi tro lai hien thi.' :
      eventType === 'NETWORK_OFFLINE' ? 'Thiet bi mat ket noi mang.' : 'Thiet bi co ket noi mang tro lai.';
    writeExamEvent_(context.id, attemptId, Number(a.round_no), eventType, eventType === 'PAGE_VISIBLE' ? durationMs : 0, detail, 'NEW', clientEventId);
    updateById_('Attempts', 'attempt_id', attemptId, { last_seen_at: nowIso_() });
    cache.put(dedupeKey, '1', APP.SESSION_TTL);
    return { ok: true, eventType: eventType, eventAt: nowIso_() };
  } finally { lock.releaseLock(); }
}

function getPublicLeaderboard(roundNo) {
  assertInitialized_();
  roundNo = String(roundNo);
  var attempts = readRows_('Attempts');
  var configuredRounds = readRows_('Rounds').sort(function (a, b) { return Number(a.round_no) - Number(b.round_no); });
  var roundsCount = configuredRounds.length;
  var lastRoundNo = roundsCount ? Number(configuredRounds[configuredRounds.length - 1].round_no) : 0;
  var activeCompetition = publicActiveCompetition_();
  var people = readRows_('Participants');
  var peopleById = {};
  var eligible = {};
  people.forEach(function (p) {
    if (!p || !p.participant_id) return;
    peopleById[p.participant_id] = p;
    eligible[p.participant_id] = participantIsAwardEligible_(p);
  });
  // Only locked predictions are eligible for public display; unsent drafts are never published.
  var predictionByKey = {};
  readRows_('Predictions').forEach(function (p) {
    if (!p || !bool_(p.locked) || String(p.predicted_perfect_count) === '' || !isFinite(Number(p.predicted_perfect_count))) return;
    predictionByKey[String(p.participant_id || '') + '|' + Number(p.round_no || 0)] = Number(p.predicted_perfect_count);
  });
  var scopeMessage = 'Bảng thành tích chung ghi nhận thí sinh có bài thi hợp lệ đã nộp và đã đồng ý thông báo quyền riêng tư hiện hành; bảng hiển thị họ tên, đơn vị tham gia, kết quả và dự đoán đã khóa cùng bài thi. Bảng xét giải riêng chỉ gồm thí sinh Chi đoàn thôn Ba Lăng đã được BTC xác minh. Thứ hạng chung không tự tạo quyền nhận giải.';
  var awardMessage = 'Bảng xét giải chính thức chỉ dành cho thí sinh đã được BTC xác minh thuộc Chi đoàn thôn Ba Lăng và đã đồng ý thông báo quyền riêng tư hiện hành. Thí sinh ở đơn vị khác vẫn xuất hiện trong bảng thành tích chung nhưng không thuộc diện xét giải của Chi đoàn Ba Lăng.';
  var currentNoticeVersion = String(getSetting_('PRIVACY_NOTICE_VERSION') || '');
  var consentedIds = {};
  if (currentNoticeVersion) readRows_('ParticipantConsents').forEach(function (c) { if (String(c.notice_version) === currentNoticeVersion && c.status !== 'REVOKED') consentedIds[String(c.participant_id)] = true; });
  people.forEach(function (p) { if (p.privacy_consent_at && String(p.privacy_notice_version || '') === currentNoticeVersion) consentedIds[String(p.participant_id)] = true; });
  var multiUnitUpgradeDone = PropertiesService.getScriptProperties().getProperty('SYSTEM_V381_MULTI_UNIT_LEADERBOARD') === '1';
  var disclosureReady = multiUnitUpgradeDone && getSetting_('PRIVACY_NOTICE_PUBLISHED') === 'true' && getSetting_('REGISTRATION_ENABLED') === 'true' && !!currentNoticeVersion;
  if (!disclosureReady) return { published: false, blockedByPrivacy: true, noticeMessage: 'Bảng thành tích tạm ẩn cho đến khi BTC chạy nâng cấp V3.8.1, rà soát và xuất bản thông báo quyền riêng tư mới về việc công khai đơn vị tham gia.' , rows: [], allRows: [], awardRows: [], scopeMessage: scopeMessage, awardMessage: awardMessage };
  function validSubmitted_(a) {
    var p = peopleById[a.participant_id];
    return a && a.status === 'SUBMITTED' && !!p && p.status === 'APPROVED' && !!consentedIds[String(p.participant_id)];
  }
  function sortAndRank_(rows, overall) {
    rows.sort(function (a, b) {
      if (overall) return b.score - a.score || b.lastRoundScore - a.lastRoundScore || b.applicationCorrectCount - a.applicationCorrectCount || a.totalTime - b.totalTime;
      return b.score - a.score || a.timeTakenSeconds - b.timeTakenSeconds;
    });
    return assignRanks_(rows, function (a, b) {
      if (overall) return a.score === b.score && a.lastRoundScore === b.lastRoundScore && a.applicationCorrectCount === b.applicationCorrectCount && a.totalTime === b.totalTime;
      return a.score === b.score && a.timeTakenSeconds === b.timeTakenSeconds;
    });
  }
  function packageRows_(allRows, overall) {
    var awardSource = allRows.filter(function (row) { return row.awardEligible === true; }).map(function (row) { return Object.assign({}, row); });
    var rankedAll = sortAndRank_(allRows.map(function (row) { return Object.assign({}, row); }), overall);
    var rankedAwards = sortAndRank_(awardSource, overall);
    // Public tables expose only display name, unit and result; internal IDs and eligibility flags stay server-side.
    rankedAll.concat(rankedAwards).forEach(function (row) { delete row.participantId; delete row.awardEligible; });
    var unitSet = {};
    rankedAll.forEach(function (row) { unitSet[row.unit || 'Chưa cập nhật đơn vị'] = true; });
    return {
      published: true,
      rows: rankedAwards, // Backward compatibility: legacy clients still receive the Ba Lăng award-eligible ranking only.
      allRows: rankedAll,
      awardRows: rankedAwards,
      scopeMessage: scopeMessage,
      awardMessage: awardMessage,
      stats: { totalParticipants: rankedAll.length, participatingUnits: Object.keys(unitSet).length, awardEligibleParticipants: rankedAwards.length }, competition: activeCompetition, roundsCount: roundsCount, lastRoundNo: lastRoundNo
    };
  }

  var overall = roundNo === 'all';
  if (overall) {
    if (getSetting_('FINAL_LEADERBOARD_PUBLISHED') !== 'true') return { published: false, rows: [], allRows: [], awardRows: [], scopeMessage: scopeMessage, awardMessage: awardMessage };
    var totals = {};
    attempts.filter(validSubmitted_).forEach(function (a) {
      var p = peopleById[a.participant_id];
      if (!totals[a.participant_id]) totals[a.participant_id] = {
        participantId: a.participant_id,
        fullName: p.full_name || 'Thí sinh',
        unit: p.unit || 'Chưa cập nhật đơn vị',
        awardEligible: eligible[a.participant_id] === true,
        score: 0, completedRounds: 0, totalTime: 0, lastRoundScore: 0, applicationCorrectCount: 0, predictionsByRound: {}
      };
      var overallPrediction = predictionByKey[String(a.participant_id) + '|' + Number(a.round_no || 0)];
      if (typeof overallPrediction !== 'undefined') totals[a.participant_id].predictionsByRound[String(Number(a.round_no))] = overallPrediction;
      totals[a.participant_id].score += Number(a.score || 0);
      totals[a.participant_id].completedRounds++;
      totals[a.participant_id].totalTime += Number(a.time_taken_seconds || 0);
      totals[a.participant_id].applicationCorrectCount += Number(a.application_correct_count || 0);
      if (Number(a.round_no) === lastRoundNo) totals[a.participant_id].lastRoundScore = Number(a.score || 0);
    });
    // Vòng không tham gia được tính 0 điểm; chỉ bài nộp hợp lệ của tài khoản đang được phép dự thi được đưa vào bảng.
    return packageRows_(Object.keys(totals).map(function (key) { return totals[key]; }), true);
  }

  var n = Number(roundNo);
  var round = findById_('Rounds', 'round_no', String(n));
  if (!round || !bool_(round.leaderboard_published)) return { published: false, rows: [], allRows: [], awardRows: [], scopeMessage: scopeMessage, awardMessage: awardMessage };
  var rows = attempts.filter(function (a) { return Number(a.round_no) === n && validSubmitted_(a); }).map(function (a) {
    var p = peopleById[a.participant_id];
    return {
      participantId: a.participant_id,
      fullName: p.full_name || 'Thí sinh',
      unit: p.unit || 'Chưa cập nhật đơn vị',
      awardEligible: eligible[a.participant_id] === true,
      score: Number(a.score || 0),
      predictedPerfectCount: (function () { var value = predictionByKey[String(a.participant_id) + '|' + n]; return typeof value === 'undefined' ? null : value; })(),
      correctCount: Number(a.correct_count || 0),
      questionCount: (function () { try { return JSON.parse(a.question_ids_json || '[]').length; } catch (e) { return 0; } })(),
      timeTakenSeconds: Number(a.time_taken_seconds || 0)
    };
  });
  return packageRows_(rows, false);
}

/** Tao cau hinh kiem thu tu Apps Script editor. Khong goi tu trinh duyet. */
function configureWebAppLoadTest_(webAppUrl) {
  webAppUrl = String(webAppUrl || '').trim();
  if (!/^https:\/\/script\.google\.com\/macros\/s\/.+\/exec$/.test(webAppUrl)) throw new Error('Hay dan URL Web App ket thuc bang /exec.');
  var secret = Utilities.getUuid().replace(/-/g, '') + Utilities.getUuid().replace(/-/g, '');
  var props = PropertiesService.getScriptProperties();
  props.setProperties({ LOAD_TEST_WEBAPP_URL: webAppUrl, LOAD_TEST_SECRET: secret, LOAD_TEST_SECRET_HASH: secretHash_(secret, 'loadtest') });
  Logger.log('Da luu URL Web App va bi mat kiem thu vao Script Properties. Khong chia se Script Properties.');
  return 'Da cau hinh kiem thu. Hay chay runWebAppLoadTest_() khi khong co cuoc thi dang dien ra.';
}

/** Tu lay URL cua Web App dang trien khai; chay thu cong trong Apps Script editor. */
function configureLoadTestForCurrentDeployment_() {
  var service = ScriptApp.getService();
  var url = service && service.getUrl ? service.getUrl() : '';
  if (!url) throw new Error('Chua co Web App duoc trien khai. Hay Deploy truoc, sau do chay lai ham nay.');
  return configureWebAppLoadTest_(url);
}

/** Chay tu Apps Script editor sau khi deploy moi nhat. Tao 28 request HTTP dong thoi toi Web App that. */
function runWebAppLoadTest_() {
  assertInitialized_();
  var props = PropertiesService.getScriptProperties();
  var url = props.getProperty('LOAD_TEST_WEBAPP_URL');
  var secret = props.getProperty('LOAD_TEST_SECRET');
  if (!url || !secret) throw new Error('Chua cau hinh URL Web App. Chay configureWebAppLoadTest_(url) truoc.');
  var runId = 'LT-' + Utilities.getUuid().replace(/-/g, '').substring(0, 14).toUpperCase();
  props.setProperties({ ACTIVE_LOAD_TEST_RUN_ID: runId, ACTIVE_LOAD_TEST_EXPIRES: String(Date.now() + 180000) });
  var count = APP.LOAD_TEST_MAX;
  var requests = [];
  for (var i = 1; i <= count; i++) requests.push({
    url: url, method: 'post', contentType: 'application/json', muteHttpExceptions: true,
    payload: JSON.stringify({ action: 'loadTestProbe', secret: secret, runId: runId, requestNo: i })
  });
  var start = Date.now();
  var responses;
  try { responses = UrlFetchApp.fetchAll(requests); }
  finally { props.deleteProperty('ACTIVE_LOAD_TEST_RUN_ID'); props.deleteProperty('ACTIVE_LOAD_TEST_EXPIRES'); }
  var results = responses.map(function (response, i) {
    var body = {};
    try { body = JSON.parse(response.getContentText()); } catch (e) { body = { ok: false, error: 'Phan hoi khong phai JSON.' }; }
    return { requestNo: i + 1, httpCode: response.getResponseCode(), ok: body.ok === true && response.getResponseCode() === 200, durationMs: Number(body.durationMs || 0), lockWaitMs: Number(body.lockWaitMs || 0), error: body.error || '' };
  });
  var passed = results.filter(function (r) { return r.ok; }).length;
  var durations = results.filter(function (r) { return r.ok; }).map(function (r) { return r.durationMs; }).sort(function (a, b) { return a - b; });
  var locks = results.filter(function (r) { return r.ok; }).map(function (r) { return r.lockWaitMs; }).sort(function (a, b) { return a - b; });
  var summary = {
    runId: runId, concurrencyRequested: count, successful: passed, failed: count - passed,
    wallClockMs: Date.now() - start, medianServerMs: percentile_(durations, 0.50), p95ServerMs: percentile_(durations, 0.95),
    medianLockWaitMs: percentile_(locks, 0.50), maxLockWaitMs: locks.length ? locks[locks.length - 1] : null,
    results: results
  };
  audit_('SCRIPT_EDITOR', 'WEBAPP_LOAD_TEST', 'LOAD_TEST', runId, JSON.stringify({ successful: passed, failed: count - passed, wallClockMs: summary.wallClockMs, p95ServerMs: summary.p95ServerMs }));
  Logger.log(JSON.stringify(summary, null, 2));
  return summary;
}

function adminGetLoadTestHistory(token, limit) {
  requireAdmin_(token);
  return readRows_('LoadTestResults').slice(-Math.min(Number(limit) || 100, 500)).reverse();
}

/** Xoa ket qua kiem thu tai (khong xoa ket qua cuoc thi). */
function adminClearLoadTestResults(token) {
  requireAdmin_(token);
  var sh = getSheet_('LoadTestResults');
  var last = sh.getLastRow();
  if (last > 1) sh.deleteRows(2, last - 1);
  audit_('ADMIN', 'CLEAR_LOAD_TEST_RESULTS', 'LOAD_TEST', 'ALL', 'Xoa cac ban ghi kiem thu tai khong chua du lieu thi sinh.');
  return { ok: true };
}

/** Cai trigger hang ngay; chay thu cong trong Apps Script editor sau khi da xuat ban chinh sach. */
function installPrivacyRetentionTrigger_() {
  assertInitialized_();
  var exists = ScriptApp.getProjectTriggers().some(function (t) { return t.getHandlerFunction() === 'runPrivacyRetentionCleanup_'; });
  if (!exists) ScriptApp.newTrigger('runPrivacyRetentionCleanup_').timeBased().everyDays(1).atHour(3).create();
  Logger.log(exists ? 'Trigger bao ve du lieu da ton tai.' : 'Da cai trigger don dep du lieu hang ngay.');
  return { ok: true, alreadyInstalled: exists };
}

/** Rut gon/vo danh hoa du lieu ca nhan khi het han theo thong bao da cong bo. */
function runPrivacyRetentionCleanup_() {
  assertInitialized_();
  if (getSetting_('PRIVACY_NOTICE_PUBLISHED') !== 'true') return { ok: false, message: 'Chua co thong bao quyen rieng tu duoc xuat ban.' };
  var notices = readRows_('PrivacyNotices');
  var noticeByVersion = {};
  notices.forEach(function (row) { if (row.status === 'PUBLISHED') { try { noticeByVersion[row.notice_version] = JSON.parse(row.notice_json); } catch (e) {} } });
  var currentNotice = getPublishedPrivacyNotice_();
  if (currentNotice) noticeByVersion[currentNotice.noticeVersion] = currentNotice;
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  var contactCount = 0, identityCount = 0, referenceTablesUpdated = 0;
  try {
    var people = readRows_('Participants');
    var activeConsentById = {};
    readRows_('ParticipantConsents').forEach(function (c) { if (c.status !== 'REVOKED') activeConsentById[String(c.participant_id)] = c; });
    people.forEach(function (person) {
      var activeConsent = activeConsentById[String(person.participant_id)];
      if (!activeConsent) return; // No consent for this contest: do not apply this contest's retention notice to the person.
      var notice = noticeByVersion[String(activeConsent.notice_version || '')] || null;
      if (!notice) return;
      var eventEnd = new Date(String(notice.eventEndDate) + 'T23:59:59+07:00').getTime();
      if (!eventEnd || isNaN(eventEnd)) return;
      var now = Date.now();
      var contactDue = now >= eventEnd + Number(notice.contactRetentionDays) * 86400000;
      var identityDue = now >= eventEnd + Number(notice.resultRetentionDays) * 86400000;
      var patch = {};
      if (contactDue && !person.contact_data_purged_at) {
        patch.dob = ''; patch.phone = ''; patch.username = ''; patch.code_salt = ''; patch.code_hash = ''; patch.password_salt = ''; patch.password_hash = ''; patch.account_status = 'ANONYMIZED'; patch.phone_verified_at = ''; patch.otp_requested_at = ''; patch.password_reset_requested_at = '';
        patch.last_login_at = ''; patch.contact_data_purged_at = nowIso_();
        patch.session_version = Number(person.session_version || 1) + 1;
        contactCount++;
      }
      if (identityDue && !person.identity_data_anonymized_at) {
        var oldId = String(person.participant_id);
        var anonymousId = 'ANON-' + Utilities.getUuid().replace(/-/g, '').substring(0, 14).toUpperCase();
        patch.participant_id = anonymousId;
        patch.full_name = 'Thí sinh ẩn danh ' + anonymousId.slice(-4);
        patch.notes = '';
        patch.identity_data_anonymized_at = nowIso_();
        patch.session_version = Number(patch.session_version || person.session_version || 1) + 1;
        updateParticipantReferencesForAnonymization_(oldId, anonymousId);
        identityCount++;
        referenceTablesUpdated += 5;
      }
      if (Object.keys(patch).length) updateById_('Participants', 'participant_id', person.participant_id, patch);
    });
    audit_('RETENTION_TRIGGER', 'PRIVACY_RETENTION_CLEANUP', 'PARTICIPANTS', 'BATCH', 'Xoa thong tin lien he: ' + contactCount + '; thay ma va an danh ten: ' + identityCount + '.');
  } finally { lock.releaseLock(); }
  return { ok: true, contactDataPurged: contactCount, identitiesAnonymized: identityCount, referenceTablesUpdated: referenceTablesUpdated };
}

/** Thay participant_id cu bang ma an danh trong cac bang lien ket; khong giu bang doi chieu cu. */
function updateParticipantReferencesForAnonymization_(oldId, anonymousId) {
  var db = getDb_();
  var competitions = readRows_('Competitions');
  ['Attempts', 'Predictions', 'Certificates', 'ExamEvents'].forEach(function (name) {
    var sheets = [];
    if (competitions.length) competitions.forEach(function (c) { var sh = db.getSheetByName(competitionSheetName_(c.competition_id, name)); if (sh) sheets.push(sh); });
    // Keep compatibility with legacy installations whose V3.9 migration has not yet run.
    var legacy = db.getSheetByName(name); if (legacy) sheets.push(legacy);
    sheets.forEach(function (sh) {
      var data = sh.getDataRange().getValues();
      if (data.length < 2) return;
      var headers = data[0], idx = headers.indexOf('participant_id');
      if (idx < 0) return;
      var changed = false;
      for (var r = 1; r < data.length; r++) if (String(data[r][idx]) === oldId) { data[r][idx] = anonymousId; changed = true; }
      if (changed) sh.getRange(2, 1, data.length - 1, headers.length).setValues(data.slice(1));
    });
  });
  var logs = getSheet_('AuditLogs');
  var logData = logs.getDataRange().getValues();
  if (logData.length > 1) {
    var h = logData[0], actorIdx = h.indexOf('actor'), entityIdx = h.indexOf('entity_id'), detailIdx = h.indexOf('detail'), changedLogs = false;
    for (var i = 1; i < logData.length; i++) {
      if (actorIdx >= 0 && String(logData[i][actorIdx]) === oldId) { logData[i][actorIdx] = anonymousId; changedLogs = true; }
      if (entityIdx >= 0 && String(logData[i][entityIdx]) === oldId) { logData[i][entityIdx] = anonymousId; changedLogs = true; }
      if (detailIdx >= 0 && String(logData[i][detailIdx]).indexOf(oldId) >= 0) { logData[i][detailIdx] = String(logData[i][detailIdx]).split(oldId).join(anonymousId); changedLogs = true; }
    }
    if (changedLogs) logs.getRange(2, 1, logData.length - 1, h.length).setValues(logData.slice(1));
  }
}

/** Upgrade V3.7.6: migrate participants from manually issued access codes to self-service phone/password accounts. Run once after backup. */
/** Multi-competition workspace layer V3.9.0.
 * Each deployment activates one competition at a time. Archived/upcoming contests
 * retain isolated Sheets for their question bank, rounds, attempts and results.
 */
function competitionSheetName_(competitionId, tableName) {
  var token = String(competitionId || '').replace(/[^A-Za-z0-9]/g, '').substring(0, 14);
  return 'CMP_' + token + '_' + String(tableName || '').substring(0, 40);
}
function activeCompetitionId_() {
  return String(PropertiesService.getScriptProperties().getProperty('ACTIVE_COMPETITION_ID') || '').trim();
}
function readRowsFromSheet_(sh) {
  if (!sh || sh.getLastRow() < 2) return [];
  var values = sh.getDataRange().getValues(), headers = values[0].map(String);
  return values.slice(1).filter(function (row) { return row.some(function (v) { return v !== ''; }); }).map(function (row) {
    var out = {}; headers.forEach(function (h, i) { out[h] = sheetCellValue_(row[i], h); }); return out;
  });
}
function getCompetitionSheet_(competitionId, tableName) {
  var name = competitionSheetName_(competitionId, tableName);
  var sh = getDb_().getSheetByName(name);
  if (!sh) throw new Error('Cuộc thi chưa có vùng dữ liệu riêng: ' + tableName + '. Hãy kiểm tra migration V3.9.0.');
  return sh;
}

// V4.2.0: durable snapshot of round metadata, independent from the active workspace.
var COMPETITION_ROUND_ARCHIVE_SHEET_ = 'CompetitionRoundArchive';
var COMPETITION_ROUND_ARCHIVE_HEADERS_ = ['competition_id','competition_code','competition_title','year','organizer','round_no','round_title','description','scheduled_at','end_at','duration_seconds','question_count','status','leaderboard_published','prediction_open','updated_at','archived_at','source_workspace'];
function ensureCompetitionRoundArchiveSheet_() {
  var db = getDb_();
  var sh = db.getSheetByName(COMPETITION_ROUND_ARCHIVE_SHEET_);
  if (!sh) {
    sh = db.insertSheet(COMPETITION_ROUND_ARCHIVE_SHEET_);
    sh.getRange(1, 1, 1, COMPETITION_ROUND_ARCHIVE_HEADERS_.length).setValues([COMPETITION_ROUND_ARCHIVE_HEADERS_]);
    sh.setFrozenRows(1);
    sh.getRange(1, 1, 1, COMPETITION_ROUND_ARCHIVE_HEADERS_.length).setFontWeight('bold').setBackground('#123A70').setFontColor('#FFFFFF');
    return sh;
  }
  var lastColumn = Math.max(1, sh.getLastColumn());
  var headers = sh.getRange(1, 1, 1, lastColumn).getValues()[0].map(String);
  if (!headers.some(function (h) { return String(h || '').trim(); })) {
    sh.getRange(1, 1, 1, COMPETITION_ROUND_ARCHIVE_HEADERS_.length).setValues([COMPETITION_ROUND_ARCHIVE_HEADERS_]);
  } else {
    var missing = COMPETITION_ROUND_ARCHIVE_HEADERS_.filter(function (h) { return headers.indexOf(h) < 0; });
    if (missing.length) sh.getRange(1, headers.length + 1, 1, missing.length).setValues([missing]);
  }
  sh.setFrozenRows(1);
  return sh;
}
function readCompetitionRoundArchiveRows_(competitionId) {
  var sh = getDb_().getSheetByName(COMPETITION_ROUND_ARCHIVE_SHEET_);
  if (!sh) return [];
  var rows = readRowsFromSheet_(sh).filter(function (r) { return String(r.competition_id || '') === String(competitionId || ''); });
  // Snapshots are append-only: keep the most recent valid version per round.
  // If a later write is interrupted, the preceding complete snapshot remains usable.
  var latestByRound = {};
  rows.forEach(function (row, index) {
    var key = String(Number(row.round_no || 0));
    var timestamp = String(row.archived_at || '');
    var current = latestByRound[key];
    if (!current || timestamp > current.timestamp || (timestamp === current.timestamp && index > current.index)) {
      latestByRound[key] = { row: row, timestamp: timestamp, index: index };
    }
  });
  return Object.keys(latestByRound).map(function (key) { return latestByRound[key].row; })
    .sort(function (a, b) { return Number(a.round_no || 0) - Number(b.round_no || 0); });
}
function snapshotCompetitionRounds_(competitionId, reason) {
  competitionId = String(competitionId || '').trim();
  if (!competitionId) throw new Error('Không có mã cuộc thi để lưu bản chụp vòng thi.');
  var db = getDb_();
  var roundsSheet = db.getSheetByName(competitionSheetName_(competitionId, 'Rounds'));
  if (!roundsSheet) throw new Error('Không thể chuyển cuộc thi: thiếu sheet vòng thi nguồn ' + competitionSheetName_(competitionId, 'Rounds') + '. Dữ liệu chưa bị thay đổi.');
  var sourceRounds = readRowsFromSheet_(roundsSheet).sort(function (a, b) { return Number(a.round_no) - Number(b.round_no); });
  if (!sourceRounds.length) throw new Error('Không thể chuyển cuộc thi: workspace hiện tại không có vòng thi để lưu lịch sử. Dữ liệu chưa bị thay đổi.');
  var competition = readRows_('Competitions').filter(function (c) { return String(c.competition_id || '') === competitionId; })[0];
  if (!competition) throw new Error('Không tìm thấy thông tin cuộc thi trong sổ đăng ký; không thể chụp lịch sử vòng thi.');
  var sh = ensureCompetitionRoundArchiveSheet_();
  var data = sh.getDataRange().getValues();
  var headers = data[0].map(String);
  var idIndex = headers.indexOf('competition_id');
  if (idIndex < 0) throw new Error('Bảng lưu trữ vòng thi thiếu cột competition_id.');
  var archivedAt = nowIso_();
  var rows = sourceRounds.map(function (r) {
    var item = {
      competition_id: competitionId, competition_code: String(competition.code || ''),
      competition_title: String(competition.title || ''), year: Number(competition.year || 0),
      organizer: String(competition.organizer || ''), round_no: Number(r.round_no || 0),
      round_title: String(r.title || ''), description: String(r.description || ''),
      scheduled_at: r.scheduled_at || '', end_at: r.end_at || '', duration_seconds: Number(r.duration_seconds || 720),
      question_count: getRoundQuestionCount_(r), status: String(r.status || 'DRAFT'),
      leaderboard_published: bool_(r.leaderboard_published), prediction_open: bool_(r.prediction_open),
      updated_at: r.updated_at || archivedAt, archived_at: archivedAt,
      source_workspace: competitionSheetName_(competitionId, 'Rounds') + (reason ? ' [' + String(reason).substring(0, 40) + ']' : '')
    };
    return headers.map(function (h) { return item[h] === undefined ? '' : item[h]; });
  });
  // Append this complete snapshot in one batch; never clear an older snapshot first.
  // Reads select the latest version per round_no, preserving rollback evidence.
  if (rows.length) sh.getRange(sh.getLastRow() + 1, 1, rows.length, headers.length).setValues(rows);
  return { competitionId: competitionId, rounds: rows.length, archivedAt: archivedAt };
}
function shiftCompetitionDateYear_(value, targetYear) {
  var raw = String(value || '').trim(), year = Number(targetYear);
  if (!raw || !Number.isInteger(year) || year < 2000 || year > 2100) return raw;
  var match = raw.match(/^(\d{4})-(\d{2})-(\d{2})(.*)$/);
  if (!match) return raw;
  var month = Number(match[2]), day = Number(match[3]);
  var maxDay = new Date(Date.UTC(year, month, 0)).getUTCDate();
  day = Math.min(day, maxDay);
  return String(year) + '-' + match[2] + '-' + String(day).padStart(2, '0') + match[4];
}
function createCompetitionWorkspace_(competitionId, sourceCompetitionId, options) {
  options = options || {};
  var ss = getDb_();
  var created = [];
  COMPETITION_SCOPED_TABLES_.forEach(function (table) {
    var targetName = competitionSheetName_(competitionId, table);
    if (ss.getSheetByName(targetName)) return;
    var source = sourceCompetitionId ? ss.getSheetByName(competitionSheetName_(sourceCompetitionId, table)) : ss.getSheetByName(table);
    if (sourceCompetitionId && !source) throw new Error('Thiếu bảng ' + table + ' trong workspace nguồn ' + sourceCompetitionId + '. Không thể sao chép lẫn dữ liệu từ cuộc thi khác.');
    var target;
    if (source) target = source.copyTo(ss).setName(targetName);
    else {
      target = ss.insertSheet(targetName);
      var headers = SCHEMAS[table] || [];
      if (headers.length) target.getRange(1, 1, 1, headers.length).setValues([headers]);
    }
    created.push(targetName);
    ensureOneSheetSchema_(target, table);
    if (options.fresh && ['Attempts', 'ExamEvents', 'Predictions', 'Certificates', 'SiteConfigVersions', 'PrivacyNotices', 'ParticipantConsents'].indexOf(table) >= 0) {
      if (target.getLastRow() > 1) target.deleteRows(2, target.getLastRow() - 1);
    }
    if (options.fresh && table === 'Rounds') {
      var rows = readRowsFromSheet_(target), targetYear = Number((options.meta || {}).year || new Date().getFullYear());
      rows.forEach(function (r) {
        var key = String(r.round_no);
        updateSheetRowByKey_(target, 'round_no', key, {
          scheduled_at: shiftCompetitionDateYear_(r.scheduled_at, targetYear),
          end_at: shiftCompetitionDateYear_(r.end_at, targetYear),
          status: 'DRAFT', leaderboard_published: false, prediction_open: false,
          actual_perfect_count: 0, updated_at: nowIso_()
        });
      });
    }
    if (options.fresh && table === 'Questions' && options.copyQuestions === false) {
      if (target.getLastRow() > 1) target.deleteRows(2, target.getLastRow() - 1);
    } else if (options.fresh && table === 'Questions') {
      readRowsFromSheet_(target).forEach(function (q) { updateSheetRowByKey_(target, 'question_id', String(q.question_id), { status: 'DRAFT' }); });
    }
  });
  if (options.fresh) {
    var desiredRoundCount = Number((options.meta || {}).roundsCount || 4);
    resizeCompetitionRounds_(competitionId, desiredRoundCount, Number((options.meta || {}).year || new Date().getFullYear()));
  }
  if (options.fresh) {
    var meta = options.meta || {};
    var settings = getDb_().getSheetByName(competitionSheetName_(competitionId, 'Settings'));
    var settingsRows = readRowsFromSheet_(settings);
    var settingValues = {};
    settingsRows.forEach(function (r) { settingValues[String(r.key)] = String(r.value || ''); });
    settingValues.FINAL_LEADERBOARD_PUBLISHED = 'false';
    settingValues.REGISTRATION_START_AT = String(meta.registrationStartAt || '');
    settingValues.REGISTRATION_END_AT = String(meta.registrationEndAt || '');
    settingValues.PRIVACY_NOTICE_PUBLISHED = 'false';
    settingValues.REGISTRATION_ENABLED = 'false';
    settingValues.PRIVACY_NOTICE_VERSION = '';
    settingValues.SITE_CONFIG_VERSION = '1';
    try {
      var privacyDraft = JSON.parse(settingValues.PRIVACY_CONFIG_JSON || '{}');
      if (privacyDraft && privacyDraft.eventEndDate) {
        var oldEnd = String(privacyDraft.eventEndDate).match(/^(\d{4})-(\d{2})-(\d{2})$/);
        if (oldEnd) { var endYear = Number(meta.year || new Date().getFullYear()), endMonth = Number(oldEnd[2]), endDay = Number(oldEnd[3]); var maxEndDay = new Date(Date.UTC(endYear, endMonth, 0)).getUTCDate(); privacyDraft.eventEndDate = String(endYear) + '-' + oldEnd[2] + '-' + String(Math.min(endDay, maxEndDay)).padStart(2, '0'); settingValues.PRIVACY_CONFIG_JSON = JSON.stringify(privacyDraft); }
      }
    } catch (privacyDateError) { throw new Error('Không thể điều chỉnh ngày kết thúc trong cấu hình quyền riêng tư của cuộc thi mới: ' + privacyDateError.message); }
    ['SITE_CONFIG_DRAFT_JSON', 'SITE_CONFIG_PUBLISHED_JSON'].forEach(function (key) {
      if (!settingValues[key]) return;
      try {
        var cfg = JSON.parse(settingValues[key]);
        cfg.competitionTitle = meta.title || cfg.competitionTitle;
        cfg.organizationName = meta.organizer || cfg.organizationName;
        cfg.year = Number(meta.year || cfg.year || new Date().getFullYear());
        cfg.heroTitleLine1 = 'CUỘC THI TRỰC TUYẾN';
        cfg.heroTitleLine2 = String(meta.title || cfg.competitionTitle || '');
        cfg.heroDescription = 'Chào mừng bạn đến với ' + String(meta.title || cfg.competitionTitle || 'cuộc thi trực tuyến') + ' do ' + String(meta.organizer || cfg.organizationName || 'Ban Tổ chức') + ' tổ chức.';
        // New contests start with manually editable event labels and no anniversary pre-filled.
        cfg.eventLabel = 'CUỘC THI TRỰC TUYẾN ' + String(cfg.year);
        cfg.eventLabelPrefix = '';
        cfg.anniversaryEnabled = false;
        cfg.anniversaryMode = 'MANUAL';
        cfg.anniversaryAuto = false;
        cfg.anniversaryNumberManual = 0;
        cfg.anniversaryNumber = 0;
        cfg.anniversaryText = '';
        if (cfg.anniversaryLabel === undefined) cfg.anniversaryLabel = 'NĂM TUỔI TRẺ';
        cfg.footerText = 'HỆ THỐNG CUỘC THI TRỰC TUYẾN';
        if (cfg.resultAnnouncementAt) cfg.resultAnnouncementAt = shiftCompetitionDateYear_(cfg.resultAnnouncementAt, cfg.year);
        else cfg.resultAnnouncementAt = String(cfg.year) + '-03-26T18:00:00+07:00';
        cfg.siteName = cleanText_((meta.title || cfg.siteName || 'Cuộc thi trực tuyến').toUpperCase(), 100);
        cfg.version = 'CMP-' + String(competitionId).slice(-8) + '-1';
        cfg.publishedAt = '';
        var roundSheet = getDb_().getSheetByName(competitionSheetName_(competitionId, 'Rounds'));
        var roundRows = readRowsFromSheet_(roundSheet);
        cfg.rounds = roundRows.map(function (r) { return { roundNo: Number(r.round_no), title: r.title, description: r.description || '', scheduledAt: r.scheduled_at, endAt: r.end_at || '', questionCount: getRoundQuestionCount_(r), durationMinutes: Math.max(5, Math.round(Number(r.duration_seconds || 720) / 60)) }; });
        settingValues[key] = JSON.stringify(cfg);
      } catch (e) {}
    });
    replaceSheetRowsFromObjects_(settings, SCHEMAS.Settings, Object.keys(settingValues).map(function (key) { return { key: key, value: settingValues[key], updated_at: nowIso_() }; }));
  }
  return created;
}
function resizeCompetitionRounds_(competitionId, desiredCount, targetYear) {
  desiredCount = Number(desiredCount || 4);
  if (!Number.isInteger(desiredCount) || desiredCount < 1 || desiredCount > 12) throw new Error('Số vòng thi cần nằm trong khoảng 1–12.');
  var db = getDb_();
  var roundsSheet = db.getSheetByName(competitionSheetName_(competitionId, 'Rounds'));
  var questionsSheet = db.getSheetByName(competitionSheetName_(competitionId, 'Questions'));
  if (!roundsSheet || !questionsSheet) throw new Error('Workspace thiếu bảng Rounds hoặc Questions khi tạo cuộc thi.');
  var rows = readRowsFromSheet_(roundsSheet).sort(function (a, b) { return Number(a.round_no) - Number(b.round_no); });
  if (!rows.length) throw new Error('Không có mẫu vòng thi nguồn để tạo workspace mới.');
  rows = rows.filter(function (r) { return Number(r.round_no) <= desiredCount; });
  while (rows.length < desiredCount) {
    var previous = rows[rows.length - 1];
    var start = new Date(previous.scheduled_at).getTime();
    if (!isFinite(start)) start = new Date(Number(targetYear), 2, 3, 19, 30).getTime();
    start += 7 * 24 * 60 * 60 * 1000;
    var end = start + 90 * 60 * 1000;
    var fmt = function (ms) { return Utilities.formatDate(new Date(ms), APP.TZ, "yyyy-MM-dd'T'HH:mm:ss") + '+07:00'; };
    var nextNo = rows.length + 1;
    rows.push({
      round_no: nextNo,
      title: 'Chủ đề Vòng ' + nextNo + ' (BTC cần cập nhật)',
      scheduled_at: fmt(start),
      duration_seconds: 720,
      status: 'DRAFT',
      leaderboard_published: false,
      prediction_open: false,
      actual_perfect_count: 0,
      question_count: 10,
      updated_at: nowIso_(),
      description: 'Ban Tổ chức bổ sung chủ đề, mô tả và ngân hàng câu hỏi cho vòng này trước khi xuất bản.',
      end_at: fmt(end)
    });
  }
  rows = rows.map(function (r, index) {
    r.round_no = index + 1;
    r.scheduled_at = shiftCompetitionDateYear_(r.scheduled_at, targetYear);
    r.end_at = shiftCompetitionDateYear_(r.end_at, targetYear);
    r.status = 'DRAFT'; r.leaderboard_published = false; r.prediction_open = false; r.actual_perfect_count = 0; r.updated_at = nowIso_();
    return r;
  });
  replaceSheetRowsFromObjects_(roundsSheet, SCHEMAS.Rounds, rows);
  var questions = readRowsFromSheet_(questionsSheet).filter(function (q) { return Number(q.round_no) <= desiredCount; });
  replaceSheetRowsFromObjects_(questionsSheet, SCHEMAS.Questions, questions);
  return { roundsCount: rows.length, questionCount: questions.length };
}

function ensureOneSheetSchema_(sheet, tableName) {
  if (!sheet) throw new Error('Thiếu sheet dữ liệu: ' + tableName);
  var headers = SCHEMAS[tableName] || [];
  if (!headers.length) return;
  if (sheet.getLastRow() === 0) { sheet.getRange(1, 1, 1, headers.length).setValues([headers]); protectTextColumns_(sheet, tableName); return; }
  var existing = sheet.getRange(1, 1, 1, Math.max(1, sheet.getLastColumn())).getValues()[0].map(String);
  var missing = headers.filter(function (h) { return existing.indexOf(h) < 0; });
  if (missing.length) sheet.getRange(1, existing.length + 1, 1, missing.length).setValues([missing]);
  protectTextColumns_(sheet, tableName);
  sheet.setFrozenRows(1);
}
function updateSheetRowByKey_(sheet, key, value, patch) {
  if (!sheet || sheet.getLastRow() < 2) return false;
  var data = sheet.getDataRange().getValues(), headers = data[0].map(String), keyIndex = headers.indexOf(key);
  if (keyIndex < 0) throw new Error('Thiếu khóa ' + key + ' trong bảng ' + sheet.getName());
  for (var r = 1; r < data.length; r++) if (String(data[r][keyIndex]) === String(value)) {
    Object.keys(patch).forEach(function (field) { var i = headers.indexOf(field); if (i >= 0) data[r][i] = patch[field]; });
    sheet.getRange(r + 1, 1, 1, headers.length).setValues([data[r]]); return true;
  }
  return false;
}
function replaceSheetRowsFromObjects_(sheet, schema, rows) {
  var headers = sheet.getLastColumn() ? sheet.getRange(1, 1, 1, sheet.getLastColumn()).getValues()[0].map(String) : schema.slice();
  if (!headers.length) headers = schema.slice();
  if (sheet.getLastRow() > 1) sheet.deleteRows(2, sheet.getLastRow() - 1);
  if (rows && rows.length) sheet.getRange(2, 1, rows.length, headers.length).setValues(rows.map(function (row) { return headers.map(function (h) { return row[h] === undefined ? '' : row[h]; }); }));
}
function bootstrapInitialCompetitionWorkspace_(ss) {
  var props = PropertiesService.getScriptProperties();
  if (props.getProperty('ACTIVE_COMPETITION_ID')) return;
  ensureSchema_(ss);
  var cfg = {};
  try { cfg = JSON.parse(readRowsFromSheet_(ss.getSheetByName('Settings')).filter(function (r) { return r.key === 'SITE_CONFIG_PUBLISHED_JSON'; })[0].value); } catch (e) { cfg = defaultSiteConfig_(); }
  var id = 'CMP-BALANG-2027';
  createCompetitionWorkspace_(id, '', { fresh: false });
  var comps = ss.getSheetByName('Competitions');
  if (!readRowsFromSheet_(comps).some(function (r) { return r.competition_id === id; })) {
    appendObjectToSheet_(comps, { competition_id: id, code: 'BA-LANG-2027', title: cfg.competitionTitle || 'TỰ HÀO TUỔI TRẺ BA LĂNG', year: Number(cfg.year) || 2027, organizer: cfg.organizationName || 'CHI ĐOÀN THÔN BA LĂNG', description: 'Cuộc thi mặc định được khởi tạo cùng website.', registration_start_at: '', registration_end_at: '', status: 'ACTIVE', created_at: nowIso_(), updated_at: nowIso_(), created_by: 'SYSTEM', activated_at: nowIso_(), archived_at: '', template_competition_id: '', rounds_count: 4, workspace_version: '3.9.7' });
  }
  props.setProperty('ACTIVE_COMPETITION_ID', id);
  props.setProperty('SYSTEM_V390_MULTI_COMPETITION', '1');
}
function appendObjectToSheet_(sheet, obj) {
  var headers = sheet.getRange(1, 1, 1, sheet.getLastColumn()).getValues()[0].map(String);
  sheet.appendRow(headers.map(function (h) { return obj[h] === undefined ? '' : obj[h]; }));
}
function upgradeMultiCompetitionV390() {
  assertInitialized_();
  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    var ss = getDb_(); ensureSchema_(ss);
    var props = PropertiesService.getScriptProperties();
    var activeId = activeCompetitionId_();
    if (activeId && ss.getSheetByName(competitionSheetName_(activeId, 'Rounds')) && readRows_('Competitions').some(function (c) { return c.competition_id === activeId; })) {
      COMPETITION_SCOPED_TABLES_.forEach(function (table) {
        var scopedName = competitionSheetName_(activeId, table);
        var scopedSheet = ss.getSheetByName(scopedName);
        if (!scopedSheet) { scopedSheet = ss.insertSheet(scopedName); ensureOneSheetSchema_(scopedSheet, table); }
        else ensureOneSheetSchema_(scopedSheet, table);
      });
      var consentBackfill = backfillLegacyParticipantConsents_();
      props.setProperty('SYSTEM_V390_MULTI_COMPETITION', '1');
      return { ok: true, unchanged: true, consentBackfilled: consentBackfill.inserted, activeCompetitionId: activeId, message: 'Lớp quản lý nhiều cuộc thi V3.9.0 đã được thiết lập.' };
    }
    activeId = activeId || 'CMP-BA-LANG-2027';
    createCompetitionWorkspace_(activeId, '', { fresh: false });
    COMPETITION_SCOPED_TABLES_.forEach(function (table) { ensureOneSheetSchema_(getCompetitionSheet_(activeId, table), table); });
    var baseCfg = {};
    try { baseCfg = JSON.parse(getSetting_('SITE_CONFIG_PUBLISHED_JSON') || getSetting_('SITE_CONFIG_DRAFT_JSON') || '{}'); } catch (e) {}
    var row = readRows_('Competitions').filter(function (c) { return c.competition_id === activeId; })[0];
    if (!row) appendObject_('Competitions', { competition_id: activeId, code: 'BA-LANG-2027', title: baseCfg.competitionTitle || 'TỰ HÀO TUỔI TRẺ BA LĂNG', year: Number(baseCfg.year) || 2027, organizer: baseCfg.organizationName || 'CHI ĐOÀN THÔN BA LĂNG', description: 'Cuộc thi hiện tại được chuyển vào workspace độc lập; dữ liệu cũ được giữ nguyên.', registration_start_at: '', registration_end_at: '', status: 'ACTIVE', created_at: nowIso_(), updated_at: nowIso_(), created_by: 'MIGRATION-V390', activated_at: nowIso_(), archived_at: '', template_competition_id: '', rounds_count: 4, workspace_version: '3.9.7' });
    props.setProperty('ACTIVE_COMPETITION_ID', activeId);
    props.setProperty('SYSTEM_V390_MULTI_COMPETITION', '1');
    props.setProperty('SYSTEM_VERSION', APP.VERSION);
    var consentBackfill = backfillLegacyParticipantConsents_();
    audit_('SCRIPT_EDITOR', 'UPGRADE_MULTI_COMPETITION_V390', 'SYSTEM', activeId, 'Tách dữ liệu cuộc thi hiện tại vào workspace riêng, không xóa dữ liệu gốc.');
    return { ok: true, activeCompetitionId: activeId, consentBackfilled: consentBackfill.inserted, message: 'Đã tạo workspace riêng cho cuộc thi hiện tại. Các sheet cũ được giữ nguyên để dự phòng.' };
  } finally { lock.releaseLock(); }
}
function requireMultiCompetitionReady_() {
  var props = PropertiesService.getScriptProperties();
  if (!activeCompetitionId_() || props.getProperty('SYSTEM_V390_MULTI_COMPETITION') !== '1') {
    throw new Error('Chưa thiết lập vùng dữ liệu nhiều cuộc thi. Hãy sao lưu Google Sheets, sau đó chạy upgradeMultiCompetitionV390() một lần trong Apps Script editor trước khi dùng chức năng này.');
  }
}
function registrationWindowState_() {
  var enabled = getSetting_('REGISTRATION_ENABLED') === 'true'; // getPublishedPrivacyNotice_ separately enforces that a notice is actually published.
  var start = String(getSetting_('REGISTRATION_START_AT') || ''), end = String(getSetting_('REGISTRATION_END_AT') || ''), now = Date.now();
  if (!enabled) return { open: false, status: 'CLOSED', startAt: start, endAt: end, message: 'Ban Tổ chức chưa mở đăng ký hoặc chưa xuất bản thông báo quyền riêng tư.' };
  if (start && isFinite(new Date(start).getTime()) && now < new Date(start).getTime()) return { open: false, status: 'UPCOMING', startAt: start, endAt: end, message: 'Chưa đến thời gian mở đăng ký.' };
  if (end && isFinite(new Date(end).getTime()) && now >= new Date(end).getTime()) return { open: false, status: 'CLOSED', startAt: start, endAt: end, message: 'Đã hết thời gian đăng ký.' };
  return { open: true, status: 'OPEN', startAt: start, endAt: end, message: 'Đăng ký đang mở.' };
}
function publicActiveCompetition_() {
  var id = activeCompetitionId_();
  if (!id) return null;
  var c = readRows_('Competitions').filter(function (x) { return String(x.competition_id) === id; })[0];
  if (!c) return null;
  var coverAvailable = false;
  try { coverAvailable = !!getCompetitionCoverRecord_(id); } catch (coverReadError) { console.warn('Cannot read active competition cover metadata: ' + coverReadError.message); }
  return { competitionId: id, code: c.code, title: c.title, year: Number(c.year), organizer: c.organizer, description: c.description, status: c.status, registrationStartAt: c.registration_start_at || '', registrationEndAt: c.registration_end_at || '', roundsCount: Number(c.rounds_count || 4), coverAvailable: coverAvailable };
}
/**
 * Public, read-only archive of competitions that were previously activated.
 * Returns only competition and round metadata; never returns questions, answers,
 * participant records, attempts, phone numbers, or private workspace settings.
 * Each archive entry is read from its own CMP_<competitionId>_Rounds sheet.
 */
function getPublicCompetitionHistory() {
  assertInitialized_();
  var activeId = activeCompetitionId_();
  var props = PropertiesService.getScriptProperties();
  if (!activeId || props.getProperty('SYSTEM_V390_MULTI_COMPETITION') !== '1') {
    return { ok: true, competitions: [], message: 'Kho lưu trữ cuộc thi sẽ hiển thị sau khi thiết lập quản lý nhiều cuộc thi.' };
  }

  var now = Date.now();
  var db = getDb_();
  var registry = readRows_('Competitions');
  // Read the independent asset registry once, then match cover flags by competition ID.
  var coverMap = getCompetitionCoverAvailabilityMap_();
  var history = [];

  function dateValue_(value) {
    if (!value) return 0;
    var time = value instanceof Date ? value.getTime() : new Date(value).getTime();
    return isFinite(time) ? time : 0;
  }
  function publicDate_(value) {
    if (!value) return '';
    if (value instanceof Date) return Utilities.formatDate(value, APP.TZ, "yyyy-MM-dd'T'HH:mm:ssXXX");
    return String(value);
  }
  function lifecycle_(round) {
    var stored = String(round.status || 'DRAFT').toUpperCase();
    var start = dateValue_(round.scheduled_at);
    var end = dateValue_(round.end_at);
    if (stored === 'CLOSED' || (end && now >= end)) return 'FINISHED';
    if (stored === 'OPEN' && start && end && now >= start && now < end) return 'ONGOING';
    return 'UPCOMING';
  }

  registry.forEach(function (c) {
    var competitionId = String(c.competition_id || '').trim();
    var status = String(c.status || 'UNKNOWN').toUpperCase();
    if (!competitionId || competitionId === activeId) return;

    // Do not expose never-activated drafts. UPCOMING is used by the manager
    // for a contest that was activated earlier and then replaced by another.
    var wasPreviouslyActivated = !!c.activated_at || status === 'ACTIVE' || status === 'COMPLETED' || status === 'ARCHIVED' || status === 'UPCOMING';
    if (!wasPreviouslyActivated) return;

    // Prefer the durable round snapshot written before a workspace switch/archive.
    // Fall back to the original workspace and merge any missing round numbers if an
    // older/partial snapshot exists. A failure in one source must not hide the other.
    var roundsSheet = null;
    var workspaceReady = false;
    var sourceRounds = [];
    var archivedRows = [];
    try { archivedRows = readCompetitionRoundArchiveRows_(competitionId) || []; } catch (archiveReadError) { archivedRows = []; }
    try { roundsSheet = db.getSheetByName(competitionSheetName_(competitionId, 'Rounds')); } catch (workspaceLookupError) { roundsSheet = null; }
    if (archivedRows.length) {
      sourceRounds = archivedRows.map(function (r) {
        return { round_no: r.round_no, title: r.round_title, description: r.description,
          scheduled_at: r.scheduled_at, end_at: r.end_at, duration_seconds: r.duration_seconds,
          question_count: r.question_count, status: r.status, leaderboard_published: r.leaderboard_published,
          prediction_open: r.prediction_open, updated_at: r.updated_at };
      });
      workspaceReady = true;
      if (roundsSheet) {
        try {
          var liveRounds = readRowsFromSheet_(roundsSheet);
          var archivedRoundNos = {};
          sourceRounds.forEach(function (r) { archivedRoundNos[String(Number(r.round_no || 0))] = true; });
          liveRounds.forEach(function (r) {
            var roundKey = String(Number(r.round_no || 0));
            if (!archivedRoundNos[roundKey]) sourceRounds.push(r);
          });
        } catch (partialWorkspaceReadError) {
          // The complete archived snapshot remains the authoritative fallback.
        }
      }
    } else if (roundsSheet) {
      try {
        sourceRounds = readRowsFromSheet_(roundsSheet);
        workspaceReady = true;
      } catch (legacyWorkspaceReadError) {
        workspaceReady = false;
        sourceRounds = [];
      }
    }

    var rounds = sourceRounds.map(function (r) {
      var lifecycleStatus = lifecycle_(r);
      return {
        roundNo: Number(r.round_no || 0),
        title: String(r.title || ('Vòng ' + Number(r.round_no || 0))),
        description: String(r.description || ''),
        scheduledAt: publicDate_(r.scheduled_at),
        endAt: publicDate_(r.end_at),
        durationMinutes: Math.max(1, Math.round(Number(r.duration_seconds || 720) / 60)),
        questionCount: getRoundQuestionCount_(r),
        status: String(r.status || 'DRAFT').toUpperCase(),
        lifecycleStatus: lifecycleStatus,
        leaderboardPublished: bool_(r.leaderboard_published)
      };
    }).sort(function (a, b) { return a.roundNo - b.roundNo; });

    // The actual closure timestamp is more useful than the contest creation
    // timestamp. Fall back to scheduled end, archive, update, then creation.
    var sortAt = 0;
    sourceRounds.forEach(function (r) {
      if (String(r.status || '').toUpperCase() === 'CLOSED') {
        sortAt = Math.max(sortAt, dateValue_(r.updated_at));
      }
    });
    if (!sortAt) sourceRounds.forEach(function (r) { sortAt = Math.max(sortAt, dateValue_(r.end_at)); });
    if (!sortAt) sortAt = dateValue_(c.archived_at) || dateValue_(c.updated_at) || dateValue_(c.activated_at) || dateValue_(c.created_at);

    var allFinished = rounds.length > 0 && rounds.every(function (r) { return r.lifecycleStatus === 'FINISHED'; });
    var isCompleted = status === 'COMPLETED' || status === 'ARCHIVED' || allFinished;
    var displayStatus = status === 'ARCHIVED' ? 'Đã lưu trữ' : (isCompleted ? 'Đã kết thúc' : 'Đã tổ chức trước đây');
    var coverAvailable = !!coverMap[competitionId];
    history.push({
      competitionId: competitionId,
      code: String(c.code || ''),
      title: String(c.title || 'Cuộc thi'),
      year: Number(c.year || 0),
      organizer: String(c.organizer || ''),
      description: String(c.description || ''),
      status: status,
      displayStatus: displayStatus,
      isCompleted: isCompleted,
      completedAt: sortAt ? Utilities.formatDate(new Date(sortAt), APP.TZ, "yyyy-MM-dd'T'HH:mm:ssXXX") : '',
      sortAt: sortAt,
      roundsCount: rounds.length,
      coverAvailable: coverAvailable,
      workspaceReady: workspaceReady,
      workspaceMessage: workspaceReady ? '' : 'Dữ liệu vòng thi của cuộc thi này chưa có trong workspace. Ban Tổ chức cần kiểm tra bản sao lưu để khôi phục; hệ thống không tự lấy vòng của cuộc thi khác.',
      rounds: rounds
    });
  });

  history.sort(function (a, b) {
    if (a.isCompleted !== b.isCompleted) return a.isCompleted ? -1 : 1;
    return Number(b.sortAt || 0) - Number(a.sortAt || 0) || String(b.competitionId).localeCompare(String(a.competitionId));
  });
  return { ok: true, competitions: history, generatedAt: now };
}


// V4.1.0 – independent registry for competition cover images.
// The actual image bytes stay in private Drive files; this sheet stores metadata only.
var COMPETITION_ASSETS_SHEET_ = 'CompetitionAssets';
var COMPETITION_ASSETS_HEADERS_ = ['competition_id', 'asset_type', 'drive_file_id', 'file_name', 'mime_type', 'size_bytes', 'uploaded_at', 'uploaded_by', 'is_current'];

function getCompetitionAssetsSheet_(createIfMissing) {
  var db = getDb_();
  var sheet = db.getSheetByName(COMPETITION_ASSETS_SHEET_);
  if (!sheet && createIfMissing) {
    sheet = db.insertSheet(COMPETITION_ASSETS_SHEET_);
    sheet.getRange(1, 1, 1, COMPETITION_ASSETS_HEADERS_.length).setValues([COMPETITION_ASSETS_HEADERS_]);
    sheet.setFrozenRows(1);
    sheet.getRange(1, 1, 1, COMPETITION_ASSETS_HEADERS_.length).setFontWeight('bold').setBackground('#123A70').setFontColor('#FFFFFF');
  }
  if (sheet) {
    var lastColumn = Math.max(1, sheet.getLastColumn());
    var headers = sheet.getRange(1, 1, 1, lastColumn).getValues()[0].map(String);
    if (!headers.some(function (h) { return String(h || '').trim(); })) {
      sheet.getRange(1, 1, 1, COMPETITION_ASSETS_HEADERS_.length).setValues([COMPETITION_ASSETS_HEADERS_]);
    } else {
      var missing = COMPETITION_ASSETS_HEADERS_.filter(function (h) { return headers.indexOf(h) < 0; });
      if (missing.length) sheet.getRange(1, headers.length + 1, 1, missing.length).setValues([missing]);
    }
    sheet.setFrozenRows(1);
  }
  return sheet;
}

function getCompetitionCoverRecord_(competitionId) {
  competitionId = String(competitionId || '').trim();
  if (!competitionId) return null;
  var sheet = getCompetitionAssetsSheet_(false);
  if (!sheet || sheet.getLastRow() < 2) return null;
  var rows = readRowsFromSheet_(sheet).filter(function (row) {
    return String(row.competition_id || '') === competitionId && String(row.asset_type || '') === 'COVER' &&
      (row.is_current === true || String(row.is_current || '').toUpperCase() === 'TRUE' || String(row.is_current || '') === '1') && String(row.drive_file_id || '').trim();
  });
  rows.sort(function (a, b) { return String(b.uploaded_at || '').localeCompare(String(a.uploaded_at || '')); });
  return rows.length ? rows[0] : null;
}

function getCompetitionCoverAvailabilityMap_() {
  var result = {};
  try {
    var sheet = getCompetitionAssetsSheet_(false);
    if (!sheet || sheet.getLastRow() < 2) return result;
    readRowsFromSheet_(sheet).forEach(function (row) {
      var id = String(row.competition_id || '').trim();
      var current = row.is_current === true || String(row.is_current || '').toUpperCase() === 'TRUE' || String(row.is_current || '') === '1';
      if (id && row.asset_type === 'COVER' && current && row.drive_file_id) result[id] = true;
    });
  } catch (e) { console.warn('Cannot read competition cover registry: ' + e.message); }
  return result;
}

function adminUploadCompetitionCover(token, competitionId, dataUrl, fileName) {
  requireAdmin_(token);
  assertInitialized_();
  competitionId = String(competitionId || '').trim();
  if (!competitionId) throw new Error('Thiếu mã cuộc thi cần tải ảnh bìa.');
  var competition = readRows_('Competitions').filter(function (row) { return String(row.competition_id || '') === competitionId; })[0];
  if (!competition) throw new Error('Không tìm thấy cuộc thi trong sổ đăng ký.');
  var match = /^data:(image\/(?:png|jpeg|webp));base64,([A-Za-z0-9+/=]+)$/.exec(String(dataUrl || ''));
  if (!match) throw new Error('Chỉ chấp nhận ảnh PNG, JPG hoặc WebP.');
  var maxBytes = 800 * 1024;
  // Reject an oversized base64 payload before decoding it to avoid unnecessary memory use.
  if (match[2].length > Math.ceil(maxBytes * 4 / 3) + 8) throw new Error('Ảnh bìa vượt 800 KB. Hãy nén ảnh trước khi tải lên.');
  var bytes = Utilities.base64Decode(match[2]);
  if (!bytes.length || bytes.length > maxBytes) throw new Error('Ảnh bìa vượt 800 KB. Hãy nén ảnh trước khi tải lên.');
  var mime = match[1];
  // Verify the actual file signature; do not trust only the browser supplied MIME type.
  var signatureMatches = false;
  if (mime === 'image/png') signatureMatches = bytes.length >= 8 && bytes[0] === -119 && bytes[1] === 80 && bytes[2] === 78 && bytes[3] === 71 && bytes[4] === 13 && bytes[5] === 10 && bytes[6] === 26 && bytes[7] === 10;
  else if (mime === 'image/jpeg') signatureMatches = bytes.length >= 3 && (bytes[0] & 255) === 255 && (bytes[1] & 255) === 216 && (bytes[2] & 255) === 255;
  else if (mime === 'image/webp') signatureMatches = bytes.length >= 12 && String.fromCharCode.apply(null, bytes.slice(0, 4)) === 'RIFF' && String.fromCharCode.apply(null, bytes.slice(8, 12)) === 'WEBP';
  if (!signatureMatches) throw new Error('Nội dung tệp không khớp định dạng ảnh đã khai báo.');
  var safeName = cleanText_(fileName || 'competition-cover', 90).replace(/[^A-Za-z0-9._-]/g, '_');
  var expectedExtension = mime === 'image/png' ? 'png' : (mime === 'image/jpeg' ? 'jpg' : 'webp');
  var extensionMatches = mime === 'image/jpeg' ? /\.(?:jpg|jpeg)$/i.test(safeName) : new RegExp('\\.' + expectedExtension + '$', 'i').test(safeName);
  if (!extensionMatches) safeName = safeName.replace(/\.[A-Za-z0-9]{1,8}$/, '') + '.' + expectedExtension;
  var blob = Utilities.newBlob(bytes, mime, 'BLYA_COMPETITION_COVER_' + competitionId + '_' + Date.now() + '_' + safeName);
  var fileId = driveApiCreatePrivateImageFile_(blob);
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    requireAdmin_(token);
    // Re-check the registry after acquiring the write lock.
    var stillExists = readRows_('Competitions').some(function (row) { return String(row.competition_id || '') === competitionId; });
    if (!stillExists) throw new Error('Cuộc thi không còn trong sổ đăng ký; không thể gắn ảnh.');
    var sheet = getCompetitionAssetsSheet_(true);
    var data = sheet.getDataRange().getValues();
    var headers = data[0].map(String);
    var idCol = headers.indexOf('competition_id'), typeCol = headers.indexOf('asset_type'), currentCol = headers.indexOf('is_current');
    if (idCol < 0 || typeCol < 0 || currentCol < 0) throw new Error('Bảng CompetitionAssets thiếu cột bắt buộc.');
    // Prepare the complete new registry content in memory and write it in one batch.
    // The previous current row is not changed unless the replacement row is included
    // in the same successful range write.
    var updatedRows = data.slice(1).map(function (row) { return row.slice(); });
    for (var r = 0; r < updatedRows.length; r++) {
      if (String(updatedRows[r][idCol] || '') === competitionId && String(updatedRows[r][typeCol] || '') === 'COVER') {
        updatedRows[r][currentCol] = false;
      }
    }
    var newRecord = {
      competition_id: competitionId, asset_type: 'COVER', drive_file_id: fileId,
      file_name: safeName, mime_type: mime, size_bytes: bytes.length,
      uploaded_at: nowIso_(), uploaded_by: 'ADMIN', is_current: true
    };
    updatedRows.push(headers.map(function (header) { return newRecord[header] === undefined ? '' : newRecord[header]; }));
    sheet.getRange(2, 1, updatedRows.length, headers.length).setValues(updatedRows);
    audit_('ADMIN', 'UPLOAD_COMPETITION_COVER', 'COMPETITION', competitionId, 'Tải ảnh bìa ' + safeName + ' lên Drive; liên kết theo mã cuộc thi.');
    return { ok: true, competitionId: competitionId, hasCover: true, message: 'Đã tải ảnh bìa lên Google Drive và gắn với cuộc thi. Ảnh cũ được giữ trong lịch sử tệp riêng tư; ảnh mới là ảnh đang sử dụng.' };
  } catch (e) {
    // The new file remains private and unattached if the metadata write fails.
    console.error('Competition cover metadata write failed for ' + competitionId + ': ' + e.message);
    throw e;
  } finally { lock.releaseLock(); }
}

function adminClearCompetitionCover(token, competitionId) {
  requireAdmin_(token);
  competitionId = String(competitionId || '').trim();
  if (!readRows_('Competitions').some(function (row) { return String(row.competition_id || '') === competitionId; })) throw new Error('Không tìm thấy cuộc thi.');
  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    requireAdmin_(token);
    var sheet = getCompetitionAssetsSheet_(false);
    if (!sheet || sheet.getLastRow() < 2) return { ok: true, hasCover: false, message: 'Cuộc thi chưa có ảnh bìa đang sử dụng.' };
    var data = sheet.getDataRange().getValues(), headers = data[0].map(String);
    var idCol = headers.indexOf('competition_id'), typeCol = headers.indexOf('asset_type'), currentCol = headers.indexOf('is_current');
    var changed = false;
    for (var r = 1; r < data.length; r++) {
      if (String(data[r][idCol] || '') === competitionId && String(data[r][typeCol] || '') === 'COVER' &&
        (data[r][currentCol] === true || String(data[r][currentCol] || '').toUpperCase() === 'TRUE' || String(data[r][currentCol] || '') === '1')) {
        data[r][currentCol] = false; changed = true;
      }
    }
    if (changed) {
      sheet.getRange(2, 1, data.length - 1, headers.length).setValues(data.slice(1));
      audit_('ADMIN', 'CLEAR_COMPETITION_COVER', 'COMPETITION', competitionId, 'Gỡ liên kết ảnh bìa đang công khai; tệp Drive cũ được giữ để khôi phục khi cần.');
    }
    return { ok: true, hasCover: false, message: changed ? 'Đã gỡ ảnh bìa khỏi cuộc thi. Tệp ảnh cũ vẫn được giữ riêng tư trên Drive.' : 'Cuộc thi chưa có ảnh bìa đang sử dụng.' };
  } finally { lock.releaseLock(); }
}

function adminGetCompetitionCover(token, competitionId) {
  requireAdmin_(token);
  competitionId = String(competitionId || '').trim();
  if (!readRows_('Competitions').some(function (row) { return String(row.competition_id || '') === competitionId; })) throw new Error('Không tìm thấy cuộc thi.');
  var record = getCompetitionCoverRecord_(competitionId);
  if (!record) return { ok: true, competitionId: competitionId, hasCover: false, coverDataUrl: '' };
  return { ok: true, competitionId: competitionId, hasCover: true, coverDataUrl: getSiteAssetDataUrl_(record.drive_file_id), fileName: String(record.file_name || '') };
}

function getPublicCompetitionCover(competitionId) {
  assertInitialized_();
  competitionId = String(competitionId || '').trim();
  var competition = readRows_('Competitions').filter(function (row) { return String(row.competition_id || '') === competitionId; })[0];
  if (!competition) return { ok: false, hasCover: false, coverDataUrl: '' };
  var status = String(competition.status || '').toUpperCase();
  var isPublished = competitionId === activeCompetitionId_() || !!competition.activated_at || ['ACTIVE', 'UPCOMING', 'COMPLETED', 'ARCHIVED'].indexOf(status) >= 0;
  if (!isPublished) return { ok: false, hasCover: false, coverDataUrl: '' };
  var record = getCompetitionCoverRecord_(competitionId);
  if (!record) return { ok: true, hasCover: false, coverDataUrl: '' };
  return { ok: true, hasCover: true, coverDataUrl: getSiteAssetDataUrl_(record.drive_file_id), mimeType: String(record.mime_type || '') };
}

function adminListCompetitions(token) {
  requireAdmin_(token); requireMultiCompetitionReady_();
  var activeId = activeCompetitionId_();
  // Competitions is the permanent registry. Read each workspace defensively so one
  // incomplete legacy workspace cannot make every completed competition disappear.
  var registry = readRows_('Competitions');
  var db = getDb_();
  var coverMap = getCompetitionCoverAvailabilityMap_();
  return registry.map(function (c) {
    var active = String(c.competition_id) === activeId;
    var attemptCount = null, workspaceReady = true, workspaceIssue = '', missingTables = [];
    // Validate each sheet separately. A missing sheet must not abort the registry response
    // and must never cause this competition to be omitted from the history list.
    COMPETITION_SCOPED_TABLES_.forEach(function (tableName) {
      try {
        var sheet = db.getSheetByName(competitionSheetName_(c.competition_id, tableName));
        if (!sheet) { workspaceReady = false; missingTables.push(tableName); }
        else if (tableName === 'Attempts') {
          var attempts = readRowsFromSheet_(sheet);
          attemptCount = attempts.filter(function (a) { return a.status === 'SUBMITTED'; }).length;
        }
      } catch (workspaceError) {
        workspaceReady = false;
        missingTables.push(tableName + ': ' + String(workspaceError && workspaceError.message || workspaceError));
      }
    });
    if (missingTables.length) workspaceIssue = 'Thiếu/lỗi vùng dữ liệu: ' + missingTables.join(', ') + '. Bản ghi cuộc thi vẫn được giữ trong sổ đăng ký.';
    return {
      competitionId: String(c.competition_id || ''), code: String(c.code || ''), title: String(c.title || ''),
      year: Number(c.year || 0), organizer: String(c.organizer || ''), description: c.description || '',
      registrationStartAt: c.registration_start_at || '', registrationEndAt: c.registration_end_at || '',
      status: String(c.status || 'UNKNOWN'), active: active, roundsCount: Number(c.rounds_count || 4),
      hasCover: !!coverMap[String(c.competition_id || '')],
      attemptCount: attemptCount, workspaceReady: workspaceReady, workspaceIssue: workspaceIssue,
      createdAt: c.created_at || '', updatedAt: c.updated_at || ''
    };
  }).sort(function (a, b) {
    if (a.active !== b.active) return a.active ? -1 : 1;
    var rank = { DRAFT: 1, UPCOMING: 2, COMPLETED: 3, ARCHIVED: 4 };
    return (rank[a.status] || 9) - (rank[b.status] || 9) || String(b.updatedAt).localeCompare(String(a.updatedAt));
  });
}

/** Read-only round history for any competition workspace (active or inactive).
 * This endpoint reads the exact workspace sheet by competition ID. It does not use
 * getSheet_('Rounds'), because that helper intentionally routes to the active contest.
 */
function adminGetCompetitionRounds(token, competitionId) {
  requireAdmin_(token); requireMultiCompetitionReady_();
  competitionId = String(competitionId || '').trim();
  if (!competitionId) throw new Error('Thiếu mã cuộc thi cần xem vòng thi.');

  var competition = readRows_('Competitions').filter(function (c) {
    return String(c.competition_id || '') === competitionId;
  })[0];
  if (!competition) throw new Error('Không tìm thấy cuộc thi trong sổ đăng ký.');

  var db = getDb_();
  var roundsSheet = db.getSheetByName(competitionSheetName_(competitionId, 'Rounds'));
  var archivedFallback = !roundsSheet ? readCompetitionRoundArchiveRows_(competitionId) : [];
  if (!roundsSheet && !archivedFallback.length) {
    return {
      ok: true, workspaceReady: false,
      competition: { competitionId: competitionId, code: String(competition.code || ''), title: String(competition.title || ''), year: Number(competition.year || 0), status: String(competition.status || 'UNKNOWN') },
      rounds: [],
      message: 'Không tìm thấy bảng vòng thi riêng hoặc bản chụp lịch sử của cuộc thi này. Cần kiểm tra bản sao lưu; hệ thống không tự lấy vòng của cuộc thi khác.'
    };
  }

  var questionSheet = db.getSheetByName(competitionSheetName_(competitionId, 'Questions'));
  var questionRows = questionSheet ? readRowsFromSheet_(questionSheet) : [];
  var rawRoundRows = roundsSheet ? readRowsFromSheet_(roundsSheet) : archivedFallback.map(function (r) { return { round_no: r.round_no, title: r.round_title, description: r.description, scheduled_at: r.scheduled_at, end_at: r.end_at, duration_seconds: r.duration_seconds, question_count: r.question_count, status: r.status, leaderboard_published: r.leaderboard_published }; });
  var rounds = rawRoundRows.sort(function (a, b) {
    return Number(a.round_no) - Number(b.round_no);
  }).map(function (r) {
    var roundNo = Number(r.round_no);
    var roundQuestions = questionRows.filter(function (q) { return Number(q.round_no) === roundNo; });
    return {
      roundNo: roundNo,
      title: String(r.title || ('Vòng ' + roundNo)),
      description: String(r.description || ''),
      scheduledAt: r.scheduled_at instanceof Date ? Utilities.formatDate(r.scheduled_at, APP.TZ, "yyyy-MM-dd'T'HH:mm:ssXXX") : String(r.scheduled_at || ''),
      endAt: r.end_at instanceof Date ? Utilities.formatDate(r.end_at, APP.TZ, "yyyy-MM-dd'T'HH:mm:ssXXX") : String(r.end_at || ''),
      durationMinutes: Math.max(1, Math.round(Number(r.duration_seconds || 720) / 60)),
      questionCount: getRoundQuestionCount_(r),
      totalQuestionBank: roundQuestions.length,
      approvedQuestionCount: roundQuestions.filter(function (q) { return q.status === 'APPROVED' && !bool_(q.is_spare); }).length,
      status: String(r.status || 'DRAFT'),
      leaderboardPublished: bool_(r.leaderboard_published)
    };
  });

  return {
    ok: true, workspaceReady: true,
    competition: { competitionId: competitionId, code: String(competition.code || ''), title: String(competition.title || ''), year: Number(competition.year || 0), status: String(competition.status || 'UNKNOWN') },
    rounds: rounds,
    message: 'Đã đọc ' + rounds.length + ' vòng thi từ workspace riêng. Dữ liệu chỉ được xem, không thay đổi trạng thái cuộc thi đang kích hoạt.'
  };
}

function adminCreateCompetition(token, form) {
  requireAdmin_(token); requireMultiCompetitionReady_(); form = form || {};
  var code = cleanText_(form.code, 24).toUpperCase().replace(/[^A-Z0-9_-]/g, '');
  var title = cleanText_(form.title, 140), organizer = cleanText_(form.organizer, 140), year = Number(form.year);
  var description = cleanMultilineText_(form.description || '', 900);
  var roundsCount = Number(form.roundsCount || 4);
  if (!Number.isInteger(roundsCount) || roundsCount < 1 || roundsCount > 12) throw new Error('Số vòng thi phải từ 1 đến 12.');
  var startAt = String(form.registrationStartAt || '').trim(), endAt = String(form.registrationEndAt || '').trim();
  if (!/^[A-Z0-9][A-Z0-9_-]{2,23}$/.test(code)) throw new Error('Mã cuộc thi cần 3–24 ký tự, gồm chữ in hoa, số, dấu gạch ngang hoặc gạch dưới.');
  if (title.length < 5 || !organizer) throw new Error('Vui lòng nhập tên cuộc thi (ít nhất 5 ký tự) và đơn vị tổ chức.');
  if (!Number.isInteger(year) || year < 2020 || year > 2100) throw new Error('Năm tổ chức không hợp lệ.');
  if (startAt && isNaN(new Date(startAt).getTime())) throw new Error('Ngày mở đăng ký không hợp lệ.');
  if (endAt && isNaN(new Date(endAt).getTime())) throw new Error('Ngày đóng đăng ký không hợp lệ.');
  if (startAt && endAt && new Date(endAt).getTime() <= new Date(startAt).getTime()) throw new Error('Ngày đóng đăng ký phải sau ngày mở đăng ký.');
  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    requireAdmin_(token);
    if (readRows_('Competitions').some(function (c) { return String(c.code).toUpperCase() === code; })) throw new Error('Mã cuộc thi đã tồn tại.');
    var id = 'CMP-' + Utilities.getUuid().replace(/-/g, '').substring(0, 12).toUpperCase();
    var activeId = activeCompetitionId_();
    var meta = { title: title, organizer: organizer, year: year, roundsCount: roundsCount, registrationStartAt: startAt, registrationEndAt: endAt };
    var createdSheets = createCompetitionWorkspace_(id, activeId, { fresh: true, copyQuestions: form.copyQuestionBank !== false, meta: meta });
    appendObject_('Competitions', { competition_id: id, code: code, title: title, year: year, organizer: organizer, description: description, registration_start_at: startAt, registration_end_at: endAt, status: 'DRAFT', created_at: nowIso_(), updated_at: nowIso_(), created_by: 'ADMIN', activated_at: '', archived_at: '', template_competition_id: activeId, rounds_count: roundsCount, workspace_version: '4.3.0' });
    audit_('ADMIN', 'CREATE_COMPETITION', 'COMPETITION', id, 'Tạo cuộc thi ' + title + '; tạo ' + createdSheets.length + ' vùng dữ liệu riêng.');
    return { ok: true, competitionId: id, code: code, status: 'DRAFT', roundsCount: roundsCount, createdSheets: createdSheets.length, message: 'Đã tạo cuộc thi độc lập ở trạng thái Bản nháp với ' + roundsCount + ' vòng thi. Lịch được sao chép và dịch năm; BTC cần rà soát ngày giờ trước khi xuất bản. Ảnh bìa có thể tải ngay tại biểu mẫu tạo cuộc thi hoặc cập nhật trong danh sách cuộc thi. Nhãn sự kiện và nội dung kỷ niệm được BTC nhập thủ công trong Cài đặt website. Ngân hàng câu hỏi được sao chép sang trạng thái chờ duyệt.' };
  } finally { lock.releaseLock(); }
}
function adminActivateCompetition(token, competitionId) {
  requireAdmin_(token); requireMultiCompetitionReady_(); competitionId = String(competitionId || '').trim();
  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    requireAdmin_(token);
    var target = readRows_('Competitions').filter(function (c) { return c.competition_id === competitionId; })[0];
    if (!target) throw new Error('Không tìm thấy cuộc thi.');
    if (target.status === 'ARCHIVED' || target.status === 'COMPLETED') throw new Error('Cuộc thi đã lưu trữ/kết thúc. Hãy tạo bản sao mới nếu muốn tổ chức lại.');
    var currentId = activeCompetitionId_();
    if (currentId === competitionId) return { ok: true, unchanged: true, message: 'Cuộc thi này đang được kích hoạt.' };
    // Validate the entire target workspace before changing the current activation.
    COMPETITION_SCOPED_TABLES_.forEach(function (table) {
      var scopedSheet = getCompetitionSheet_(competitionId, table);
      ensureOneSheetSchema_(scopedSheet, table);
    });
    if (currentId) {
      var currentAttempts = readRowsFromSheet_(getCompetitionSheet_(currentId, 'Attempts'));
      if (currentAttempts.some(function (a) { return a.status === 'IN_PROGRESS'; })) throw new Error('Không thể chuyển cuộc thi khi còn thí sinh đang làm bài. Hãy chờ hoặc xử lý các lượt thi đang mở.');
      var currentRounds = readRowsFromSheet_(getCompetitionSheet_(currentId, 'Rounds'));
      // Snapshot first. If this fails, do not switch ACTIVE_COMPETITION_ID.
      snapshotCompetitionRounds_(currentId, 'SWITCH_TO_' + competitionId);
      var nowMs = Date.now();
      var oldStatus = currentRounds.length && currentRounds.every(function (r) {
        var endMs = r.end_at ? new Date(r.end_at).getTime() : 0;
        return String(r.status || '').toUpperCase() === 'CLOSED' || (isFinite(endMs) && endMs > 0 && nowMs >= endMs);
      }) ? 'COMPLETED' : 'UPCOMING';
      updateById_('Competitions', 'competition_id', currentId, { status: oldStatus, updated_at: nowIso_() });
    }
    PropertiesService.getScriptProperties().setProperty('ACTIVE_COMPETITION_ID', competitionId);
    updateById_('Competitions', 'competition_id', competitionId, { status: 'ACTIVE', activated_at: nowIso_(), updated_at: nowIso_() });
    audit_('ADMIN', 'ACTIVATE_COMPETITION', 'COMPETITION', competitionId, 'Kích hoạt cuộc thi; website chuyển sang workspace riêng của cuộc thi này.');
    return { ok: true, activeCompetitionId: competitionId, message: 'Đã kích hoạt cuộc thi. Mỗi thời điểm chỉ có một cuộc thi hoạt động trên website này.' };
  } finally { lock.releaseLock(); }
}
function adminArchiveCompetition(token, competitionId) {
  requireAdmin_(token); requireMultiCompetitionReady_(); competitionId = String(competitionId || '').trim();
  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    requireAdmin_(token);
    if (competitionId === activeCompetitionId_()) throw new Error('Không thể lưu trữ cuộc thi đang hoạt động. Hãy kích hoạt cuộc thi khác trước.');
    var c = readRows_('Competitions').filter(function (x) { return x.competition_id === competitionId; })[0];
    if (!c) throw new Error('Không tìm thấy cuộc thi.');
    if (c.status === 'ARCHIVED') return { ok: true, unchanged: true };
    var attempts = readRowsFromSheet_(getCompetitionSheet_(competitionId, 'Attempts'));
    if (attempts.some(function (a) { return a.status === 'IN_PROGRESS'; })) throw new Error('Cuộc thi còn lượt đang làm bài; không thể lưu trữ.');
    snapshotCompetitionRounds_(competitionId, 'ARCHIVE');
    updateById_('Competitions', 'competition_id', competitionId, { status: 'ARCHIVED', archived_at: nowIso_(), updated_at: nowIso_() });
    audit_('ADMIN', 'ARCHIVE_COMPETITION', 'COMPETITION', competitionId, 'Lưu trữ cuộc thi; giữ nguyên lịch sử và dữ liệu.');
    return { ok: true };
  } finally { lock.releaseLock(); }
}

// V4.2.0: guarded reset. The active competition shell and site identity remain usable.
function clearSheetRowsPreservingHeader_(sheet) {
  if (!sheet || sheet.getLastRow() < 2 || sheet.getLastColumn() < 1) return 0;
  var count = sheet.getLastRow() - 1;
  sheet.getRange(2, 1, count, sheet.getLastColumn()).clearContent();
  return count;
}
function createFullDatabaseBackupBeforeReset_() {
  var props = PropertiesService.getScriptProperties();
  var spreadsheetId = String(props.getProperty('SPREADSHEET_ID') || '').trim();
  if (!spreadsheetId) throw new Error('Không tìm thấy SPREADSHEET_ID; không thể sao lưu nên hệ thống không thực hiện xóa.');
  var stamp = Utilities.formatDate(new Date(), APP.TZ, 'yyyyMMdd_HHmmss');
  var name = 'BA_LANG_BACKUP_BEFORE_WEBSITE_RESET_' + stamp;
  var response = UrlFetchApp.fetch('https://www.googleapis.com/drive/v3/files/' + encodeURIComponent(spreadsheetId) + '/copy?supportsAllDrives=true&fields=id,name,webViewLink', {
    method: 'post', contentType: 'application/json', payload: JSON.stringify({ name: name }),
    headers: { Authorization: 'Bearer ' + ScriptApp.getOAuthToken() }, muteHttpExceptions: true
  });
  var code = response.getResponseCode();
  if (code < 200 || code >= 300) throw new Error('Không tạo được bản sao lưu Google Sheets (HTTP ' + code + '). Dữ liệu chưa bị xóa.');
  var copied = JSON.parse(response.getContentText() || '{}');
  if (!copied.id) throw new Error('Drive API không trả mã bản sao lưu. Dữ liệu chưa bị xóa.');
  return { id: String(copied.id), name: String(copied.name || name), url: String(copied.webViewLink || ('https://docs.google.com/spreadsheets/d/' + copied.id + '/edit')) };
}
function verifyAdminPasswordForDangerousAction_(password) {
  var cache = CacheService.getScriptCache();
  var lockedUntil = Number(cache.get('ADMIN_RESET_LOCK_UNTIL') || 0);
  if (Date.now() < lockedUntil) throw new Error('Chức năng xóa dữ liệu đang tạm khóa do nhập sai mật khẩu nhiều lần. Vui lòng thử lại sau.');
  var props = PropertiesService.getScriptProperties();
  var salt = props.getProperty('ADMIN_PASSWORD_SALT');
  var expected = props.getProperty('ADMIN_PASSWORD_HASH');
  var actual = salt ? secretHash_(String(password || ''), salt) : '';
  if (!salt || !expected || actual !== expected) {
    var fails = Number(cache.get('ADMIN_RESET_FAILS') || 0) + 1;
    if (fails >= 5) {
      cache.put('ADMIN_RESET_LOCK_UNTIL', String(Date.now() + 15 * 60 * 1000), 15 * 60);
      cache.remove('ADMIN_RESET_FAILS');
    } else cache.put('ADMIN_RESET_FAILS', String(fails), 15 * 60);
    throw new Error('Mật khẩu BTC không chính xác. Dữ liệu chưa bị xóa.');
  }
  cache.remove('ADMIN_RESET_FAILS');
  cache.remove('ADMIN_RESET_LOCK_UNTIL');
}
function adminResetWebsiteData(token, currentPassword, confirmationPhrase) {
  assertInitialized_();
  requireMultiCompetitionReady_();
  if (String(confirmationPhrase || '').trim() !== 'XOA DU LIEU') throw new Error('Bạn phải nhập chính xác cụm từ XOA DU LIEU để xác nhận.');
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    requireAdmin_(token);
    verifyAdminPasswordForDangerousAction_(currentPassword);
    var activeId = activeCompetitionId_();
    if (!activeId) throw new Error('Không có cuộc thi đang kích hoạt. Không thể đặt lại an toàn.');
    var db = getDb_();
    var activeRow = readRows_('Competitions').filter(function (c) { return String(c.competition_id || '') === activeId; })[0];
    if (!activeRow) throw new Error('Cuộc thi đang kích hoạt không có trong sổ đăng ký. Dữ liệu chưa bị xóa.');
    // Validate current workspace and round sheet before making the backup/reset.
    COMPETITION_SCOPED_TABLES_.forEach(function (table) { getCompetitionSheet_(activeId, table); });
    var roundsSheet = getCompetitionSheet_(activeId, 'Rounds');
    if (readRowsFromSheet_(roundsSheet).length < 1) throw new Error('Cuộc thi đang kích hoạt chưa có vòng thi. Dữ liệu chưa bị xóa.');

    // A full Spreadsheet copy is mandatory. If Drive cannot create it, abort the reset.
    var backup = createFullDatabaseBackupBeforeReset_();
    try {
    var deleted = { competitions: 0, participantRows: 0, questionRows: 0, attemptRows: 0, otherWorkspaceSheets: 0 };

    // Clear all shared participant identities; this invalidates every participant session.
    deleted.participantRows = clearSheetRowsPreservingHeader_(db.getSheetByName('Participants'));

    // Keep the current competition's definitions as a clean reusable shell; clear all actual submissions and results.
    var clearTables = ['Questions','Attempts','ExamEvents','Predictions','Certificates','SiteConfigVersions','PrivacyNotices','ParticipantConsents'];
    clearTables.forEach(function (table) {
      var sh = getCompetitionSheet_(activeId, table);
      var removed = clearSheetRowsPreservingHeader_(sh);
      if (table === 'Questions') deleted.questionRows = removed;
      if (table === 'Attempts') deleted.attemptRows = removed;
    });
    var activeRounds = readRowsFromSheet_(roundsSheet);
    activeRounds.forEach(function (r) {
      updateSheetRowByKey_(roundsSheet, 'round_no', String(r.round_no), {
        status: 'DRAFT', leaderboard_published: false, prediction_open: false,
        actual_perfect_count: 0, updated_at: nowIso_()
      });
    });
    // Keep branding and the current competition's round/site configuration, but close registration until privacy is republished.
    setSetting_('FINAL_LEADERBOARD_PUBLISHED', 'false');
    setSetting_('REGISTRATION_ENABLED', 'false');
    setSetting_('PRIVACY_NOTICE_PUBLISHED', 'false');
    setSetting_('PRIVACY_NOTICE_VERSION', '');

    // Remove every previous competition record and its workspaces; the active shell stays intact.
    var competitionsSheet = db.getSheetByName('Competitions');
    var compData = competitionsSheet.getDataRange().getValues();
    var compHeaders = compData[0].map(String), compIdIndex = compHeaders.indexOf('competition_id');
    if (compIdIndex < 0) throw new Error('Bảng Competitions thiếu cột competition_id; bản sao lưu đã tạo tại ' + backup.url + '.');
    var keptCompetitionRows = compData.slice(1).filter(function (row) { return String(row[compIdIndex] || '') === activeId; });
    deleted.competitions = Math.max(0, compData.length - 1 - keptCompetitionRows.length);
    if (competitionsSheet.getLastRow() > 1) competitionsSheet.getRange(2, 1, competitionsSheet.getLastRow() - 1, competitionsSheet.getLastColumn()).clearContent();
    if (keptCompetitionRows.length) competitionsSheet.getRange(2, 1, keptCompetitionRows.length, compHeaders.length).setValues(keptCompetitionRows);
    updateById_('Competitions', 'competition_id', activeId, { status: 'ACTIVE', archived_at: '', updated_at: nowIso_() });

    // The registry is already reduced to the active row, so use the backup's previous rows for workspace cleanup.
    var priorCompetitionIds = compData.slice(1).map(function (row) { return String(row[compIdIndex] || ''); }).filter(function (id) { return id && id !== activeId; });
    priorCompetitionIds.forEach(function (id) {
      COMPETITION_SCOPED_TABLES_.forEach(function (table) {
        var sh = db.getSheetByName(competitionSheetName_(id, table));
        if (sh && db.getSheets().length > 1) { db.deleteSheet(sh); deleted.otherWorkspaceSheets++; }
      });
    });

    // Clear legacy root copies so no retired data can leak through an old code path.
    ['Rounds','Questions','Attempts','ExamEvents','Predictions','Certificates','ParticipantConsents','PrivacyNotices','SiteConfigVersions','LoadTestResults'].forEach(function (name) {
      var sh = db.getSheetByName(name);
      if (sh) clearSheetRowsPreservingHeader_(sh);
    });
    // Remove historical cover links and archived round snapshots except for the active contest's current cover.
    var assets = db.getSheetByName(COMPETITION_ASSETS_SHEET_);
    if (assets && assets.getLastRow() > 1) {
      var assetData = assets.getDataRange().getValues(), assetHeaders = assetData[0].map(String), assetIdIndex = assetHeaders.indexOf('competition_id');
      if (assetIdIndex >= 0) {
        var activeAssetRows = assetData.slice(1).filter(function (row) { return String(row[assetIdIndex] || '') === activeId; });
        assets.getRange(2, 1, assets.getLastRow() - 1, assets.getLastColumn()).clearContent();
        if (activeAssetRows.length) assets.getRange(2, 1, activeAssetRows.length, assetHeaders.length).setValues(activeAssetRows);
      }
    }
    var archive = db.getSheetByName(COMPETITION_ROUND_ARCHIVE_SHEET_);
    if (archive) clearSheetRowsPreservingHeader_(archive);

    // Preserve the system identity/configuration, but revoke old admin sessions and record the reset.
    var props = PropertiesService.getScriptProperties();
    var nextSessionVersion = Number(props.getProperty('ADMIN_SESSION_VERSION') || 1) + 1;
    props.setProperty('ADMIN_SESSION_VERSION', String(nextSessionVersion));
    audit_('ADMIN', 'RESET_WEBSITE_DATA', 'SYSTEM', activeId,
      'Đã xóa dữ liệu thí sinh, ngân hàng câu hỏi, lượt thi, kết quả, dự đoán, chứng nhận và các cuộc thi/workspace cũ. Giữ cuộc thi đang kích hoạt ở trạng thái sạch, cấu hình nhận diện và tài khoản BTC. Backup=' + backup.id + '.');
    return {
      ok: true, backupUrl: backup.url, backupName: backup.name, activeCompetitionId: activeId,
      deleted: deleted, mustLoginAgain: true,
      message: 'Đã xóa dữ liệu hoạt động và lịch sử các cuộc thi cũ. Cuộc thi hiện tại được giữ làm khung sạch; các vòng đã chuyển về Bản nháp. Tài khoản BTC, nhận diện website và cấu hình cơ bản được giữ lại. Đăng nhập BTC lại để tiếp tục.'
    };
    } catch (resetError) {
      throw new Error('Đã tạo bản sao lưu đầy đủ trước khi bắt đầu xóa: ' + backup.url + '. Thao tác đặt lại gặp lỗi: ' + String(resetError && resetError.message || resetError) + '. Không bấm xóa thêm lần nữa; hãy kiểm tra dữ liệu và dùng bản sao lưu nếu cần khôi phục.');
    }
  } finally { lock.releaseLock(); }
}

/** Install one-minute server-side deadline sweeper. Run once manually in Apps Script editor after migration. */
function installExamMaintenanceTrigger_() {
  assertInitialized_();
  var existing = ScriptApp.getProjectTriggers().filter(function (t) { return t.getHandlerFunction() === 'processExamDeadlines_'; });
  if (!existing.length) ScriptApp.newTrigger('processExamDeadlines_').timeBased().everyMinutes(1).create();
  Logger.log(existing.length ? 'Trigger xử lý hạn thi đã tồn tại.' : 'Đã cài trigger xử lý hạn thi mỗi phút.');
  return { ok: true, installed: true, alreadyExisted: !!existing.length };
}
/** Runs from a time trigger. Grades only the answer snapshot already acknowledged by the server. */
function processExamDeadlines_() {
  assertInitialized_();
  var lock = LockService.getScriptLock();
  if (!lock.tryLock(10000)) return { ok: true, skipped: true, reason: 'LOCK_BUSY' };
  var processed = 0, failed = 0, now = Date.now();
  try {
    var expired = readRows_('Attempts').filter(function (a) { return a.status === 'IN_PROGRESS' && isFinite(new Date(a.deadline_at).getTime()) && new Date(a.deadline_at).getTime() <= now; }).slice(0, 40);
    expired.forEach(function (a) {
      try { autoSubmitAttemptOnServer_(a, 'AUTO_TIMEOUT_SERVER_TRIGGER'); processed++; }
      catch (e) { failed++; audit_('EXAM_MAINTENANCE', 'AUTO_SUBMIT_FAILED', 'ATTEMPT', a.attempt_id, String(e && e.message || e)); }
    });
    return { ok: true, processed: processed, failed: failed, checkedAt: nowIso_() };
  } finally { lock.releaseLock(); }
}

function upgradeSystemV376() {
  assertInitialized_();
  var props = PropertiesService.getScriptProperties();
  if (props.getProperty('SYSTEM_V376_UPGRADED') === '1') {
    return { ok: true, alreadyUpgraded: true, message: 'Cơ chế tài khoản số điện thoại đã được nâng cấp trước đó; không thay đổi dữ liệu lần nữa.' };
  }
  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    if (props.getProperty('SYSTEM_V376_UPGRADED') === '1') return { ok: true, alreadyUpgraded: true };
    if (readRows_('Attempts').some(function (a) { return a.status === 'IN_PROGRESS'; })) throw new Error('Không nâng cấp khi còn lượt thi đang diễn ra. Hãy đóng các lượt thi thử trước.');
    ensureSchema_(getDb_());
    var rows = readRows_('Participants'), changed = 0, revokedSessions = 0;
    rows.forEach(function (p) {
      if (p.account_migration_v376_at) return;
      var patch = {
        code_hash: '', code_salt: '', registration_ticket_hash: '',
        session_version: Number(p.session_version || 1) + 1,
        account_migration_v376_at: nowIso_()
      };
      if (!p.username && p.phone) patch.username = p.phone;
      if (p.account_status !== 'ACTIVE' || !p.phone_verified_at || !p.password_hash || !p.password_salt) {
        patch.password_hash = ''; patch.password_salt = ''; patch.account_status = 'NOT_CREATED';
        patch.phone_verified_at = '';
      }
      if (p.code_hash || p.code_salt) changed++;
      if (p.session_version) revokedSessions++;
      updateById_('Participants', 'participant_id', p.participant_id, patch);
    });
    setSetting_('PARTICIPANT_AUTH_MODE', 'PHONE_PASSWORD_OTP');
    setSetting_('PARTICIPANT_ACCESS_CODE_DISABLED', 'true');
    migrateLegacyParticipantRegistrationRules_();
    migratePrivacyDisclosureForOtp_();
    props.setProperty('SYSTEM_V376_UPGRADED', '1');
    props.setProperty('SYSTEM_VERSION', APP.VERSION);
    audit_('SYSTEM', 'UPGRADE_V376', 'SYSTEM', 'V3.7.6', 'Chuyển sang tài khoản số điện thoại/mật khẩu/OTP; xóa mã thủ công và thu hồi phiên cũ.');
    return { ok: true, participants: rows.length, legacyCodesCleared: changed, sessionsRevoked: revokedSessions, smsConfigured: getPhoneVerificationProviderStatus().configured };
  } finally { lock.releaseLock(); }
}



function migratePrivacyDisclosureForOtp_() {
  var raw = getSetting_('PRIVACY_CONFIG_JSON');
  if (raw) {
    try {
      var cfg = JSON.parse(raw);
      cfg.purpose = String(cfg.purpose || 'Tiếp nhận đăng ký tham gia cuộc thi; tạo và quản lý tài khoản; xác thực số điện thoại qua OTP SMS; xác minh tư cách xếp hạng/nhận giải đối với thí sinh thuộc Chi đoàn thôn Ba Lăng; tổ chức cuộc thi và quản lý kết quả.');
      cfg.purpose = cfg.purpose.replace(/Tiếp nhận và xác minh tư cách đoàn viên/gi, 'Tiếp nhận đăng ký tham gia cuộc thi');
      if (!/xác minh tư cách xếp hạng\/nhận giải.*Chi đoàn thôn Ba Lăng/i.test(cfg.purpose)) cfg.purpose += ' Xác minh tư cách xếp hạng/nhận giải chỉ áp dụng với thí sinh thuộc Chi đoàn thôn Ba Lăng.';
      if (cfg.purpose.indexOf('OTP SMS') < 0) cfg.purpose += ' Tạo và quản lý tài khoản dự thi; xác thực số điện thoại qua OTP SMS.';
      cfg.accessScope = String(cfg.accessScope || '');
      if (!/twilio/i.test(cfg.accessScope)) cfg.accessScope += (cfg.accessScope ? ' ' : '') + 'Twilio Verify là nhà cung cấp OTP SMS, tiếp nhận số điện thoại và trạng thái xác thực cần thiết để gửi/kiểm tra OTP.';
      setSetting_('PRIVACY_CONFIG_JSON', JSON.stringify(cfg));
    } catch (e) { throw new Error('Không thể cập nhật bản nháp thông báo quyền riêng tư để công bố việc sử dụng OTP SMS: ' + e.message); }
  }
  // Force BTC to review and republish the notice so users are informed about the SMS processor.
  setSetting_('PRIVACY_NOTICE_PUBLISHED', 'false');
  setSetting_('REGISTRATION_ENABLED', 'false');
}

/** Chạy một lần sau khi triển khai V3.7.7 để thêm cột và chốt tư cách xét giải của hồ sơ hiện hữu. */
function upgradeParticipantEligibilityV377() {
  assertInitialized_();
  var props = PropertiesService.getScriptProperties();
  if (props.getProperty('SYSTEM_V377_UPGRADED') === '1') {
    return { ok: true, alreadyUpgraded: true, message: 'Đã nâng cấp quy tắc tư cách xếp hạng V3.7.7.' };
  }
  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    if (props.getProperty('SYSTEM_V377_UPGRADED') === '1') return { ok: true, alreadyUpgraded: true };
    ensureSchema_(getDb_());
    var rows = readRows_('Participants');
    var eligible = 0, notEligible = 0;
    rows.forEach(function (p) {
      var patch = {};
      if (!String(p.award_eligible || '').trim()) {
        var qualifiesLegacy = p.unit === 'Chi đoàn thôn Ba Lăng' && p.status === 'APPROVED' && !p.registration_source;
        patch.award_eligible = qualifiesLegacy ? 'TRUE' : 'FALSE';
        patch.award_eligibility_reason = qualifiesLegacy ? 'Hồ sơ Chi đoàn thôn Ba Lăng do BTC duyệt trước V3.7.7.' : 'Chưa được xác minh đủ tư cách xếp hạng/nhận giải.';
        if (qualifiesLegacy) patch.award_verified_at = p.approved_at || nowIso_();
      }
      if (!String(p.registration_source || '').trim()) patch.registration_source = (p.unit === 'Chi đoàn thôn Ba Lăng' && p.status === 'APPROVED') ? 'BTC_ROSTER_LEGACY' : 'LEGACY_OTHER';
      if (Object.keys(patch).length) updateById_('Participants', 'participant_id', p.participant_id, patch);
      var refreshed = Object.assign({}, p, patch);
      if (participantIsAwardEligible_(refreshed)) eligible++; else notEligible++;
    });
    migrateLegacyParticipantRegistrationRules_();
    migratePrivacyPurposeForEligibilityV377_();
    props.setProperty('SYSTEM_V377_UPGRADED', '1');
    props.setProperty('SYSTEM_VERSION', APP.VERSION);
    audit_('SYSTEM', 'UPGRADE_V377', 'SYSTEM', 'V3.7.7', 'Tách quyền dự thi khỏi tư cách xếp hạng/nhận giải; chỉ hồ sơ Chi đoàn thôn Ba Lăng được BTC xác minh mới đủ điều kiện xếp hạng.');
    return { ok: true, participants: rows.length, awardEligible: eligible, notAwardEligible: notEligible, message: 'Đã nâng cấp tư cách xếp hạng/nhận giải. Người tham gia mới có thể tự đăng ký; bảng xếp hạng chỉ gồm Chi đoàn thôn Ba Lăng đã xác minh.' };
  } finally { lock.releaseLock(); }
}

/** Cập nhật mục đích xử lý dữ liệu theo cơ chế đăng ký mở; cần BTC rà soát và xuất bản lại thông báo. */
/** Chay mot lan sau khi trien khai V3.8.1: cong bo bang thanh tich da don vi va yeu cau BTC cap nhat thong bao quyen rieng tu. */
function upgradeMultiUnitLeaderboardV381() {
  assertInitialized_();
  var props = PropertiesService.getScriptProperties();
  if (props.getProperty('SYSTEM_V381_MULTI_UNIT_LEADERBOARD') === '1') {
    return { ok: true, alreadyUpgraded: true, message: 'Quy tắc bảng xếp hạng nhiều đơn vị V3.8.1 đã được áp dụng.' };
  }
  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    if (props.getProperty('SYSTEM_V381_MULTI_UNIT_LEADERBOARD') === '1') return { ok: true, alreadyUpgraded: true };
    if (readRows_('Attempts').some(function (a) { return a.status === 'IN_PROGRESS'; })) {
      throw new Error('Hãy chờ các lượt thi đang diễn ra kết thúc trước khi cập nhật bảng xếp hạng và thông báo quyền riêng tư.');
    }
    var general = 'Mọi cá nhân và đơn vị đều có thể tự đăng ký, xác thực số điện thoại và tham gia các vòng thi. Bảng thành tích chung hiển thị thí sinh có bài thi hợp lệ đã nộp cùng đơn vị tham gia. Bảng xét giải riêng chỉ dành cho thí sinh thuộc Chi đoàn thôn Ba Lăng được BTC xác minh.';
    var steps = 'Nhập họ tên, ngày sinh, đơn vị tham gia và số điện thoại.\nTự tạo mật khẩu; tên đăng nhập mặc định là số điện thoại.\nXác thực số điện thoại bằng mã OTP SMS để kích hoạt tài khoản.\nĐăng nhập và tham gia vòng thi đang mở.\nHoàn thành câu kiến thức và câu dự đoán, sau đó nộp bài.\nTheo dõi kết quả cá nhân và bảng thành tích chung của các đơn vị.\nBảng xét giải riêng chỉ gồm thí sinh Chi đoàn thôn Ba Lăng đã được BTC xác minh.';
    var publication = 'Bảng thành tích chung từng vòng và bảng tổng ghi nhận mọi thí sinh có bài thi hợp lệ đã nộp; bảng hiển thị họ tên, đơn vị tham gia và thành tích, không hiển thị ngày sinh, số điện thoại hoặc mã dự thi. Thứ hạng chung chỉ phản ánh kết quả tham gia, không quyết định tư cách nhận giải. Bảng xét giải riêng chỉ gồm thí sinh đã được BTC xác minh thuộc Chi đoàn thôn Ba Lăng. Các đơn vị khác vẫn được dự thi và xuất hiện trong bảng thành tích chung nhưng không thuộc diện xét giải của Chi đoàn Ba Lăng.';
    ['SITE_CONFIG_DRAFT_JSON', 'SITE_CONFIG_PUBLISHED_JSON'].forEach(function (key) {
      var raw = getSetting_(key);
      if (!raw) return;
      var cfg; try { cfg = JSON.parse(raw); } catch (e) { return; }
      cfg.rulesGeneralText = general;
      cfg.rulesStepsText = steps;
      cfg.rulesPublicationText = publication;
      setSetting_(key, JSON.stringify(cfg));
    });
    var privacy = getPrivacyConfig_();
    if (privacy && Object.keys(privacy).length) {
      var purpose = String(privacy.purpose || '');
      if (!/đơn vị tham gia.*bảng thành tích chung/i.test(purpose)) {
        privacy.purpose = (purpose ? purpose + ' ' : '') + 'Công bố bảng thành tích chung gồm họ tên, đơn vị tham gia và kết quả thi; bảng xét giải riêng chỉ áp dụng với thí sinh Chi đoàn thôn Ba Lăng đã được Ban Tổ chức xác minh.';
        setSetting_('PRIVACY_CONFIG_JSON', JSON.stringify(privacy));
      }
    }
    // Privacy notices are immutable. Require BTC to review and republish the expanded public-disclosure scope.
    setSetting_('PRIVACY_NOTICE_PUBLISHED', 'false');
    setSetting_('REGISTRATION_ENABLED', 'false');
    props.setProperty('SYSTEM_V381_MULTI_UNIT_LEADERBOARD', '1');
    props.setProperty('SYSTEM_VERSION', APP.VERSION);
    audit_('SYSTEM', 'UPGRADE_V381_MULTI_UNIT_LEADERBOARD', 'SYSTEM', 'V3.8.1', 'Tách bảng thành tích chung tất cả đơn vị khỏi bảng xét giải riêng Ba Lăng; yêu cầu BTC rà soát và công bố lại thông báo quyền riêng tư.');
    return { ok: true, version: APP.VERSION, message: 'Đã bật bảng thành tích chung nhiều đơn vị và bảng xét giải riêng Ba Lăng. Đăng ký tạm khóa cho đến khi BTC kiểm tra, xuất bản lại thông báo quyền riêng tư.' };
  } finally { lock.releaseLock(); }
}

function migratePrivacyPurposeForEligibilityV377_() {
  var raw = getSetting_('PRIVACY_CONFIG_JSON');
  if (!raw) return { changed: false };
  var cfg;
  try { cfg = JSON.parse(raw); } catch (e) { throw new Error('Không đọc được cấu hình quyền riêng tư khi nâng cấp V3.7.7: ' + e.message); }
  var oldPurpose = String(cfg.purpose || '');
  var purpose = oldPurpose || 'Tiếp nhận đăng ký tham gia cuộc thi; tạo và quản lý tài khoản; xác thực số điện thoại qua OTP SMS; xác minh tư cách xếp hạng/nhận giải đối với thí sinh thuộc Chi đoàn thôn Ba Lăng; tổ chức cuộc thi và quản lý kết quả.';
  purpose = purpose.replace(/Tiếp nhận và xác minh tư cách đoàn viên/gi, 'Tiếp nhận đăng ký tham gia cuộc thi');
  if (!/xác minh tư cách xếp hạng\/nhận giải.*Chi đoàn thôn Ba Lăng/i.test(purpose)) purpose += ' Xác minh tư cách xếp hạng/nhận giải chỉ áp dụng với thí sinh thuộc Chi đoàn thôn Ba Lăng.';
  cfg.purpose = purpose;
  var changed = purpose !== oldPurpose;
  if (changed) {
    setSetting_('PRIVACY_CONFIG_JSON', JSON.stringify(cfg));
    // Privacy notices are immutable. Require a fresh review/publication before new registrations.
    setSetting_('PRIVACY_NOTICE_PUBLISHED', 'false');
    setSetting_('REGISTRATION_ENABLED', 'false');
  }
  return { changed: changed };
}

function migrateLegacyParticipantRegistrationRules_() {
  ['SITE_CONFIG_DRAFT_JSON', 'SITE_CONFIG_PUBLISHED_JSON'].forEach(function (key) {
    var raw = getSetting_(key);
    if (!raw) return;
    var cfg; try { cfg = JSON.parse(raw); } catch (e) { return; }
    var changed = false;
    var general = String(cfg.rulesGeneralText || '');
    var steps = String(cfg.rulesStepsText || '');
    if (!/mọi cá nhân.*đều có thể/i.test(String(cfg.rulesAudience || '')) || !/Chi đoàn thôn Ba Lăng/i.test(String(cfg.rulesAudience || ''))) { cfg.rulesAudience = 'Mọi cá nhân và đơn vị đều có thể dự thi; chỉ Chi đoàn thôn Ba Lăng được xếp hạng nhận giải'; changed = true; }
    if (!/xác thực số điện thoại bằng mã OTP SMS/i.test(steps) || /đối chiếu.*danh sách đoàn viên|duyệt thí sinh|nhận mã dự thi/i.test(steps)) {
      cfg.rulesStepsText = 'Nhập họ tên, ngày sinh, đơn vị tham gia và số điện thoại.\nTự tạo mật khẩu; tên đăng nhập mặc định là số điện thoại.\nXác thực số điện thoại bằng mã OTP SMS để kích hoạt tài khoản.\nĐăng nhập bằng số điện thoại và mật khẩu để tham gia vòng thi đang mở.\nSau câu kiến thức cuối cùng, trả lời câu dự đoán số thí sinh đạt điểm tuyệt đối.\nKiểm tra và nộp bài; hệ thống chấm điểm sau khi nhận cả đáp án và dự đoán.\nTheo dõi kết quả cá nhân; bảng xếp hạng nhận giải chỉ gồm thí sinh Chi đoàn thôn Ba Lăng đã được BTC xác minh.';
      changed = true;
    }
    if (!/mọi cá nhân.*đều có thể/i.test(general) || !/chỉ thí sinh.*Chi đoàn thôn Ba Lăng.*xếp hạng/i.test(general)) { cfg.rulesGeneralText = 'Mọi cá nhân và đơn vị đều có thể tự tạo tài khoản, xác thực số điện thoại và tham gia các vòng thi. Chỉ thí sinh được Ban Tổ chức xác minh thuộc Chi đoàn thôn Ba Lăng mới được tính vào bảng xếp hạng chính thức và xét giải.'; changed = true; }
    var publication = String(cfg.rulesPublicationText || '');
    if (!/chỉ gồm thí sinh.*Chi đoàn thôn Ba Lăng/i.test(publication) || !/các chi đoàn khác.*vẫn được đăng ký/i.test(publication)) { cfg.rulesPublicationText = 'Điểm cá nhân hiển thị sau khi nộp bài. Bảng xếp hạng từng vòng và bảng tổng chỉ gồm thí sinh đã được Ban Tổ chức xác minh thuộc Chi đoàn thôn Ba Lăng. Các chi đoàn khác và thí sinh tự do vẫn được đăng ký, làm bài và xem kết quả cá nhân nhưng không được xếp hạng nhận giải. Bảng xếp hạng công khai sau khi Ban Tổ chức kiểm tra và công bố.'; changed = true; }
    if (/mã dự thi (riêng )?(được|do) Ban Tổ chức cấp|nhận mã dự thi/i.test(general)) {
      cfg.rulesGeneralText = 'Mọi cá nhân và đơn vị đều có thể tự tạo tài khoản, xác thực số điện thoại và tham gia các vòng thi. Chỉ thí sinh được Ban Tổ chức xác minh thuộc Chi đoàn thôn Ba Lăng mới được tính vào bảng xếp hạng chính thức và xét giải.';
      changed = true;
    }
    if (/nhận mã dự thi|mã dự thi riêng/i.test(steps)) {
      cfg.rulesStepsText = 'Nhập họ tên, ngày sinh, đơn vị tham gia và số điện thoại.\nTự tạo mật khẩu; tên đăng nhập mặc định là số điện thoại.\nXác thực số điện thoại bằng mã OTP SMS để kích hoạt tài khoản.\nĐăng nhập bằng số điện thoại và mật khẩu để tham gia vòng thi đang mở.\nSau câu kiến thức cuối cùng, trả lời câu dự đoán số thí sinh đạt điểm tuyệt đối.\nKiểm tra và nộp bài; hệ thống chấm điểm sau khi nhận cả đáp án và dự đoán.\nTheo dõi kết quả cá nhân; bảng xếp hạng nhận giải chỉ gồm thí sinh Chi đoàn thôn Ba Lăng đã được BTC xác minh.';
      changed = true;
    }
    if (changed) setSetting_(key, JSON.stringify(cfg));
  });
}

/* ------------------------------ INTERNAL HELPERS ------------------------------ */
function participantIsAwardEligible_(p) {
  if (!p || p.status !== 'APPROVED' || p.unit !== 'Chi đoàn thôn Ba Lăng') return false;
  var explicit = String(p.award_eligible || '').trim().toUpperCase();
  if (explicit) return explicit === 'TRUE' || explicit === 'YES' || explicit === '1' || explicit === 'ELIGIBLE';
  // Rows created before V3.7.7 were the BTC-managed Ba Lăng roster. New self-registrations
  // always write award_eligible=FALSE, so they can never use this legacy fallback.
  return !p.registration_source || p.registration_source === 'BTC_ROSTER' || p.registration_source === 'BTC_ROSTER_LEGACY';
}
function getActiveParticipantCount_() {
  return readRows_('Participants').filter(function (p) {
    return p.status === 'APPROVED' && p.account_status === 'ACTIVE' && !!p.phone_verified_at;
  }).length;
}
function assignRanks_(rows, isTie) { var result = []; var rank = 0; for (var i = 0; i < rows.length; i++) { if (i === 0 || !isTie(rows[i], rows[i - 1])) rank = i + 1; rows[i].rank = rank; result.push(rows[i]); } return result; }
function assertInitialized_() {
  if (PropertiesService.getScriptProperties().getProperty('SYSTEM_INITIALIZED') !== '1') throw new Error('He thong chua duoc khoi tao. Hay chay initializeSystem() trong Apps Script editor.');
}
function getDb_() {
  assertInitialized_();
  var id = PropertiesService.getScriptProperties().getProperty('SPREADSHEET_ID');
  return SpreadsheetApp.openById(id);
}
// Google Sheets tu doi chuoi giong ngay thang/so (vd "26/3/1930", "0912...") thanh Date/so.
// Dat dinh dang van ban cho cac cot chu de gia tri luon la chuoi, va chuan hoa Date khi doc ra
// (google.script.run tra ve null neu ket qua chua doi tuong Date).
var TEXT_COLUMNS_BY_TABLE_ = {
  Questions: ['question_text', 'option_a', 'option_b', 'option_c', 'option_d', 'explanation', 'source'],
  Participants: ['dob', 'phone', 'username']
};
function protectTextColumns_(sh, tableName) {
  var cols = TEXT_COLUMNS_BY_TABLE_[tableName];
  if (!sh || !cols) return;
  var headers = sh.getRange(1, 1, 1, Math.max(1, sh.getLastColumn())).getValues()[0].map(String);
  cols.forEach(function (h) {
    var i = headers.indexOf(h);
    if (i >= 0) sh.getRange(1, i + 1, sh.getMaxRows(), 1).setNumberFormat('@');
  });
}
function sheetCellValue_(v, header) {
  if (v instanceof Date) {
    if (isNaN(v.getTime())) return '';
    if (header === 'dob') return Utilities.formatDate(v, APP.TZ, 'yyyy-MM-dd');
    return Utilities.formatDate(v, APP.TZ, "yyyy-MM-dd'T'HH:mm:ssXXX");
  }
  return v;
}
function ensureSchema_(ss) {
  if (ss.getSpreadsheetTimeZone() !== APP.TZ) ss.setSpreadsheetTimeZone(APP.TZ);
  Object.keys(SCHEMAS).forEach(function (name) {
    var sh = ss.getSheetByName(name) || ss.insertSheet(name);
    var headers = SCHEMAS[name];
    if (sh.getLastRow() === 0) {
      sh.getRange(1, 1, 1, headers.length).setValues([headers]);
    } else {
      var lastColumn = Math.max(1, sh.getLastColumn());
      var existingHeaders = sh.getRange(1, 1, 1, lastColumn).getValues()[0].map(String);
      var missing = headers.filter(function (h) { return existingHeaders.indexOf(h) < 0; });
      if (missing.length) sh.getRange(1, lastColumn + 1, 1, missing.length).setValues([missing]);
      headers = sh.getRange(1, 1, 1, sh.getLastColumn()).getValues()[0].map(String);
    }
    protectTextColumns_(sh, name);
    sh.setFrozenRows(1);
    sh.getRange(1, 1, 1, headers.length).setFontWeight('bold').setBackground('#123A70').setFontColor('#FFFFFF');
    sh.autoResizeColumns(1, Math.min(headers.length, 12));
  });
  var first = ss.getSheetByName('Sheet1');
  if (first && ss.getSheets().length > 1 && first.getLastRow() === 0) ss.deleteSheet(first);
}
/** Upgrade V3.6: centralize published branding/content and round schedule/configuration without deleting existing data. Run once in Apps Script editor. */
function upgradeSystemV36() {
  assertInitialized_();
  var ss = getDb_();
  ensureSchema_(ss);
  seedDefaultSettings_(ss);
  var defaults = [
    'Lịch sử hình thành, phát triển và truyền thống vẻ vang của Đoàn TNCS Hồ Chí Minh.',
    'Cuộc đời, sự nghiệp, tư tưởng và tình cảm của Chủ tịch Hồ Chí Minh dành cho thế hệ trẻ.',
    'Điều lệ Đoàn, quyền, nhiệm vụ và trách nhiệm của người đoàn viên.',
    'Thanh niên thời đại mới, chuyển đổi số, tình nguyện, bảo vệ môi trường và xây dựng quê hương.'
  ];
  readRows_('Rounds').forEach(function (r) { if (!String(r.description || '').trim()) updateById_('Rounds', 'round_no', String(r.round_no), { description: defaults[Number(r.round_no)-1] || '' }); });
  var liveRounds = buildSiteRoundConfig_();
  function loadAndRepairConfig_(key) {
    var raw = getSetting_(key), cfg = defaultSiteConfig_();
    if (raw) { try { cfg = Object.assign(cfg, JSON.parse(raw)); } catch (e) {} }
    if (!Array.isArray(cfg.rounds) || !cfg.rounds.length || cfg.rounds.length > 12 || cfg.rounds.length !== liveRounds.length) cfg.rounds = liveRounds;
    // Repair fields introduced in V3.6 without replacing values already customized by BTC.
    if (!cfg.heroTitleLine1) cfg.heroTitleLine1 = 'TỰ HÀO';
    if (!cfg.heroTitleLine2) cfg.heroTitleLine2 = cfg.competitionTitle || 'TUỔI TRẺ BA LĂNG';
    if (!cfg.theme) cfg.theme = defaultSiteConfig_().theme;
    setSetting_(key, JSON.stringify(cfg));
    return cfg;
  }
  var published = loadAndRepairConfig_('SITE_CONFIG_PUBLISHED_JSON');
  loadAndRepairConfig_('SITE_CONFIG_DRAFT_JSON');
  var version = getSetting_('SITE_CONFIG_VERSION') || 'SITE-DEFAULT-1';
  if (!getSetting_('SITE_CONFIG_VERSION')) setSetting_('SITE_CONFIG_VERSION', version);
  if (!readRows_('SiteConfigVersions').length) {
    published.version = version;
    published.publishedAt = published.publishedAt || nowIso_();
    published.publishedBy = published.publishedBy || 'SYSTEM-MIGRATION';
    setSetting_('SITE_CONFIG_PUBLISHED_JSON', JSON.stringify(published));
    appendObject_('SiteConfigVersions', { version: version, config_json: JSON.stringify(published), published_at: published.publishedAt, published_by: published.publishedBy, summary: 'Phiên bản cấu hình ban đầu được tạo khi nâng cấp V3.6.0.' });
  }
  PropertiesService.getScriptProperties().setProperty('SYSTEM_VERSION', '3.6.0');
  audit_('SCRIPT_EDITOR', 'UPGRADE_SYSTEM', 'SYSTEM', 'v' + APP.VERSION, 'Bo sung trung tam cau hinh website, cau hinh vong thi va lich su phien ban.');
  Logger.log('Nang cap V3.6 thanh cong: ' + ss.getUrl());
  return { ok: true, version: APP.VERSION, spreadsheetUrl: ss.getUrl() };
}

/** Upgrade V3.5: add editable question count per round without deleting existing data. Run once from the Apps Script editor. */
function upgradeSystemV35() {
  assertInitialized_();
  var ss = getDb_();
  ensureSchema_(ss);
  var rounds = readRows_('Rounds');
  var attempts = readRows_('Attempts');
  rounds.forEach(function (round) {
    var configured = Number(round.question_count);
    if (!Number.isInteger(configured) || configured < APP.MIN_QUESTIONS_PER_ROUND || configured > APP.MAX_QUESTIONS_PER_ROUND) {
      var existingAttempt = attempts.filter(function (a) { return Number(a.round_no) === Number(round.round_no); })[0];
      var historicalCount = 0;
      if (existingAttempt) { try { historicalCount = JSON.parse(existingAttempt.question_ids_json || '[]').length; } catch (e) {} }
      updateById_('Rounds', 'round_no', String(round.round_no), { question_count: historicalCount || APP.DEFAULT_QUESTIONS_PER_ROUND });
    }
  });
  // Legacy predictions submitted after the old exam flow are retained and marked final.
  var submittedAttempts = attempts.filter(function (a) { return a.status === 'SUBMITTED'; });
  var predictions = readRows_('Predictions');
  predictions.forEach(function (p) {
    var wasSubmitted = submittedAttempts.some(function (a) { return a.participant_id === p.participant_id && Number(a.round_no) === Number(p.round_no); });
    if (wasSubmitted && !bool_(p.locked) && String(p.predicted_perfect_count) !== '') updateById_('Predictions', 'prediction_id', p.prediction_id, { locked: true });
  });
  seedDefaultSettings_(ss);
  PropertiesService.getScriptProperties().setProperty('SYSTEM_VERSION', '3.5.0');
  audit_('SCRIPT_EDITOR', 'UPGRADE_SYSTEM', 'SYSTEM', 'v' + APP.VERSION, 'Them cau hinh so cau moi vong; giu du lieu cu va khoa cac du doan cu cua bai da nop.');
  Logger.log('Nang cap V3.5 thanh cong: ' + ss.getUrl());
  return { ok: true, version: APP.VERSION, spreadsheetUrl: ss.getUrl() };
}

/** Chay mot lan trong editor de nang cap database len 3.4, khong xoa du lieu. */
function upgradeSystemV34() {
  assertInitialized_();
  var ss = getDb_();
  ensureSchema_(ss);
  seedDefaultSettings_(ss);
  PropertiesService.getScriptProperties().setProperty('SYSTEM_VERSION', '3.4.0');
  audit_('SCRIPT_EDITOR', 'UPGRADE_SYSTEM', 'SYSTEM', 'v3.4.0', 'Bo sung xac nhan lai thong bao quyen rieng tu, bao ve vong thi dang mo va mo rong kiem thu tai.');
  Logger.log('Nang cap database thanh cong: ' + ss.getUrl());
  return { ok: true, version: APP.VERSION, spreadsheetUrl: ss.getUrl() };
}

/** Upgrade V3.6.4: repair initialization-safe defaults, config publication schema and admin session revocation. Run once in Apps Script editor. */
function upgradeSystemV364() {
  assertInitialized_();
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    var ss = getDb_();
    ensureSchema_(ss);
    seedDefaultSettings_(ss);
    var props = PropertiesService.getScriptProperties();
    var oldSystemVersion = String(props.getProperty('SYSTEM_VERSION') || '');
    var currentSessionVersion = Number(props.getProperty('ADMIN_SESSION_VERSION') || 1);
    if (oldSystemVersion !== APP.VERSION) {
      props.setProperty('ADMIN_SESSION_VERSION', String(currentSessionVersion + 1));
    } else if (!props.getProperty('ADMIN_SESSION_VERSION')) {
      props.setProperty('ADMIN_SESSION_VERSION', '1');
    }
    props.setProperties({ SYSTEM_VERSION: '3.6.4', SYSTEM_INIT_STATE: 'COMPLETE' });
    audit_('SCRIPT_EDITOR', 'UPGRADE_SYSTEM', 'SYSTEM', 'v' + APP.VERSION, 'Bo sung khoi tao co the tiep tuc, xuat ban co rollback va thu hoi phien BTC khi doi mat khau.');
    Logger.log('Nang cap V3.6.4 thanh cong: ' + ss.getUrl());
    return { ok: true, version: APP.VERSION, spreadsheetUrl: ss.getUrl(), adminSessionsRevoked: oldSystemVersion !== APP.VERSION };
  } finally { lock.releaseLock(); }
}

/** Upgrade V3.7.0: enforce single active participant session, cancel unfinished attempts on next login, and add exam monitoring/event records. Run once outside an active exam. */
function upgradeSystemV370() {
  assertInitialized_();
  var props = PropertiesService.getScriptProperties();
  if (props.getProperty('SYSTEM_V370_UPGRADED') === '1') return { ok: true, alreadyApplied: true, message: 'Nang cap V3.7.0 da duoc ap dung truoc do.' };
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    var ss = getDb_();
    ensureSchema_(ss);
    var participants = readRows_('Participants');
    participants.forEach(function (p) {
      updateById_('Participants', 'participant_id', p.participant_id, { session_version: Number(p.session_version || 1) + 1 });
    });
    var active = readRows_('Attempts').filter(function (a) { return a.status === 'IN_PROGRESS'; });
    active.forEach(function (a) {
      var count = 0; try { count = JSON.parse(a.question_ids_json || '[]').length; } catch (e) {}
      updateById_('Attempts', 'attempt_id', a.attempt_id, {
        status: 'CANCELLED_RELOGIN', answers_json: JSON.stringify(Array(count).fill(null)), answers_revision: 0,
        answers_updated_at: nowIso_(), last_seen_at: nowIso_(),
        suspicious_flags: appendFlag_(a.suspicious_flags, 'CANCELLED_BY_V370_MIGRATION'),
        security_review_status: 'NEW', security_review_note: '', security_reviewed_by: '', security_reviewed_at: ''
      });
      writeExamEvent_(a.participant_id, a.attempt_id, Number(a.round_no), 'SESSION_REPLACED_LOGIN', 0, 'Nang cap V3.7.0: huy luot thi dang lam de thu hoi cac phien cu; can dang nhap lai va bat dau tu cau 1.', 'NEW');
      var pred = readRows_('Predictions').filter(function (x) { return x.participant_id === a.participant_id && Number(x.round_no) === Number(a.round_no) && !bool_(x.locked); })[0];
      if (pred) updateById_('Predictions', 'prediction_id', pred.prediction_id, { predicted_perfect_count: '', updated_at: nowIso_() });
    });
    setSetting_('ANTI_CHEAT_VERSION', '3.7.0');
    props.setProperties({ SYSTEM_V370_UPGRADED: '1', SYSTEM_VERSION: '3.7.0' });
    audit_('SYSTEM', 'UPGRADE_V370', 'SYSTEM', 'V3.7.0', 'Them ExamEvents, mot phien du thi, huy luot dang lam khi dang nhap moi, ghi nhan tab/network va trang BTC giam sat. So luot dang lam bi huy trong migration: ' + active.length + '.');
    Logger.log('Nang cap V3.7.0 thanh cong: ' + ss.getUrl());
    Logger.log('So luot thi dang lam da huy de thu hoi phien cu: ' + active.length);
    return { ok: true, cancelledAttempts: active.length, participantsReauthenticated: participants.length, spreadsheetUrl: ss.getUrl() };
  } finally { lock.releaseLock(); }
}

/** Upgrade V3.7.2: add the round end date/time without deleting existing data. Run once on STAGING. */
function upgradeSystemV372() {
  assertInitialized_();
  var props = PropertiesService.getScriptProperties();
  if (props.getProperty('SYSTEM_V372_UPGRADED') === '1') return { ok: true, alreadyApplied: true, message: 'Nang cap V3.7.2 da duoc ap dung truoc do.' };
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    var ss = getDb_();
    ensureSchema_(ss);
    var rounds = readRows_('Rounds');
    var updated = 0;
    rounds.forEach(function (r) {
      var endAt = String(r.end_at || '').trim();
      if (!endAt) {
        var startMs = new Date(r.scheduled_at).getTime();
        if (!isFinite(startMs)) throw new Error('Vong ' + r.round_no + ' co ngay gio bat dau khong hop le; hay sua du lieu truoc khi migration.');
        endAt = new Date(startMs + 90 * 60000).toISOString();
        updateById_('Rounds', 'round_no', String(r.round_no), { end_at: endAt, updated_at: nowIso_() });
        updated++;
      }
    });
    var liveRounds = buildSiteRoundConfig_();
    ['SITE_CONFIG_DRAFT_JSON', 'SITE_CONFIG_PUBLISHED_JSON'].forEach(function (key) {
      var raw = getSetting_(key);
      if (!raw) return;
      var cfg;
      try { cfg = JSON.parse(raw); } catch (e) { throw new Error('Khong doc duoc ' + key + '; khong tu dong ghi de cau hinh.'); }
      if (!Array.isArray(cfg.rounds) || !cfg.rounds.length || cfg.rounds.length > 12 || cfg.rounds.length !== liveRounds.length) cfg.rounds = liveRounds;
      else cfg.rounds = cfg.rounds.map(function (oldRound) {
        var live = liveRounds.filter(function (x) { return Number(x.roundNo) === Number(oldRound.roundNo); })[0];
        return Object.assign({}, oldRound, { endAt: oldRound.endAt || (live && live.endAt) || '' });
      });
      setSetting_(key, JSON.stringify(cfg));
    });
    props.setProperties({ SYSTEM_V372_UPGRADED: '1', SYSTEM_VERSION: '3.7.2' });
    audit_('SCRIPT_EDITOR', 'UPGRADE_SYSTEM', 'SYSTEM', 'v3.7.2', 'Bo sung cot end_at va cap nhat cau hinh 4 vong; so vong duoc gan mac dinh ket thuc sau 90 phut neu truoc do chua co gia tri.');
    return { ok: true, roundsUpdated: updated, spreadsheetUrl: ss.getUrl(), message: 'Da bo sung ngay gio ket thuc cho cac vong.' };
  } finally { lock.releaseLock(); }
}


/** Upgrade V3.7.3: no schema change; clarify elapsed-time result semantics and update system version. Run once on STAGING. */
function upgradeSystemV373() {
  assertInitialized_();
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    var ss = getDb_();
    ensureSchema_(ss);
    var props = PropertiesService.getScriptProperties();
    var oldVersion = String(props.getProperty('SYSTEM_VERSION') || '');
    if (oldVersion === APP.VERSION) return { ok: true, alreadyApplied: true, version: APP.VERSION, spreadsheetUrl: ss.getUrl() };
    props.setProperty('SYSTEM_VERSION', APP.VERSION);
    audit_('SCRIPT_EDITOR', 'UPGRADE_SYSTEM', 'SYSTEM', 'v' + APP.VERSION, 'Khong thay doi schema; chuan hoa nhan thoi gian lam bai thuc te va cap nhat phien ban he thong.');
    return { ok: true, version: APP.VERSION, previousVersion: oldVersion, spreadsheetUrl: ss.getUrl(), message: 'Da cap nhat phien ban V3.7.3; khong thay doi du lieu bai thi.' };
  } finally { lock.releaseLock(); }
}

/** Upgrade V3.7.1: add missing official seed questions without overwriting BTC edits. Run once on staging before opening any round. */
function upgradeSystemV371() {
  assertInitialized_();
  var props = PropertiesService.getScriptProperties();
  if (props.getProperty('SYSTEM_V371_UPGRADED') === '1') return { ok: true, alreadyApplied: true, message: 'Nang cap V3.7.1 da duoc ap dung truoc do.' };
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    var ss = getDb_();
    ensureSchema_(ss);
    var existing = readRows_('Questions'), byId = {};
    existing.forEach(function (q) { byId[String(q.question_id)] = true; });
    var seeds = getSeedQuestions_(), missing = seeds.filter(function (q) { return !byId[String(q.id)]; });
    var rounds = readRows_('Rounds'), attempts = readRows_('Attempts'), blocked = [];
    missing.forEach(function (q) {
      var round = rounds.filter(function (r) { return Number(r.round_no) === Number(q.round); })[0];
      if (!round || round.status !== 'DRAFT' || attempts.some(function (a) { return Number(a.round_no) === Number(q.round); })) blocked.push(Number(q.round));
    });
    if (blocked.length) throw new Error('Khong the bo sung ngan hang mau cho Vong ' + blocked.filter(function(x,i,a){return a.indexOf(x)===i;}).join(', ') + ' vi vong da mo/da co luot thi.');
    if (missing.length) {
      var rows = missing.map(function (q) { return [q.id, q.round, !!q.spare, 'DRAFT', q.difficulty, q.text, q.options[0], q.options[1], q.options[2], q.options[3], q.correct, q.explanation, q.source, nowIso_(), nowIso_()]; });
      var sheet = getSheet_('Questions');
      sheet.getRange(sheet.getLastRow() + 1, 1, rows.length, SCHEMAS.Questions.length).setValues(rows);
    }
    props.setProperties({ SYSTEM_V371_UPGRADED: '1', SYSTEM_VERSION: '3.7.1' });
    audit_('SCRIPT_EDITOR', 'UPGRADE_SYSTEM', 'SYSTEM', 'v3.7.1', 'Bo sung ' + missing.length + ' cau hoi mau con thieu, giu nguyen cac cau BTC da chinh sua; bo sung xoa vat ly cau hoi co kiem soat.');
    return { ok: true, addedQuestions: missing.length, totalSeedQuestions: seeds.length, spreadsheetUrl: ss.getUrl() };
  } finally { lock.releaseLock(); }
}

function seedRounds_(ss) {
  var sh = ss.getSheetByName('Rounds');
  var existingRows = readRowsFromSheet_(sh);
  var existingNumbers = {};
  existingRows.forEach(function (r) { existingNumbers[String(r.round_no)] = true; });
  var missing = ROUND_SEED.filter(function (r) { return !existingNumbers[String(r[0])]; });
  if (!missing.length) return;
  var rows = missing.map(function (r) { return r.slice(0, 9).concat([nowIso_(), r[9] || '', r[10] || '']); });
  sh.getRange(sh.getLastRow() + 1, 1, rows.length, SCHEMAS.Rounds.length).setValues(rows);
}
function defaultSiteConfigWithRounds_() {
  var cfg = defaultSiteConfig_();
  cfg.rounds = ROUND_SEED.map(function (r) { return { roundNo: Number(r[0]), title: r[1], scheduledAt: r[2], endAt: r[10], durationMinutes: Math.round(Number(r[3]) / 60), questionCount: Number(r[8]), description: r[9] }; });
  return cfg;
}
function seedDefaultSettings_(ss) {
  var sh = ss.getSheetByName('Settings');
  var existing = readRowsFromSheet_(sh);
  var existingKeys = {};
  existing.forEach(function (r) { existingKeys[String(r.key)] = true; });
  var defaultSiteConfig = defaultSiteConfigWithRounds_();
  var defaults = {
    EVENT_NAME: 'Tự hào Đoàn TNCS Hồ Chí Minh – Bản lĩnh, Tri thức, Khát vọng tuổi trẻ',
    FINAL_LEADERBOARD_PUBLISHED: 'false',
    UNIT_NAME: 'Chi đoàn thôn Ba Lăng',
    TIMEZONE: APP.TZ,
    PRIVACY_NOTICE_PUBLISHED: 'false',
    PRIVACY_NOTICE_VERSION: '',
    REGISTRATION_ENABLED: 'false',
    PRIVACY_CONFIG_JSON: JSON.stringify({
      controllerName: 'Chi đoàn thôn Ba Lăng', contactName: '', contactPhone: '', contactEmail: '',
      purpose: 'Tiếp nhận đăng ký tham gia cuộc thi; tạo và quản lý tài khoản; xác thực số điện thoại qua OTP SMS; xác minh tư cách xếp hạng/nhận giải chỉ đối với thí sinh thuộc Chi đoàn thôn Ba Lăng; tổ chức, quản lý các vòng thi theo cấu hình cuộc thi; lưu điểm, kết quả, dự đoán; công bố bảng xếp hạng; cấp và xác minh giấy chứng nhận; xử lý yêu cầu liên quan đến dữ liệu cá nhân.',
      accessScope: 'Tài khoản quản trị của Ban Tổ chức; chủ sở hữu và người được cấp quyền chỉnh sửa dự án Google Apps Script hoặc bảng tính Google Sheets; Google với vai trò nhà cung cấp hạ tầng; Twilio Verify là nhà cung cấp OTP SMS, tiếp nhận số điện thoại và trạng thái xác thực cần thiết để gửi/kiểm tra OTP. Không chia sẻ bảng tính công khai.',
      storageInfo: 'Google Sheets riêng do tài khoản triển khai tạo và quản lý; website xử lý qua Google Apps Script. Bản sao lưu tải về (nếu có) do Ban Tổ chức lưu riêng, giới hạn người truy cập.',
      contactRetentionDays: 180, resultRetentionDays: 365, eventEndDate: '2027-03-26'
    }),
    SITE_CONFIG_DRAFT_JSON: JSON.stringify(defaultSiteConfig),
    SITE_CONFIG_PUBLISHED_JSON: JSON.stringify(defaultSiteConfig),
    SITE_CONFIG_VERSION: 'SITE-DEFAULT-1'
  };
  var rows = [];
  Object.keys(defaults).forEach(function (key) { if (!existingKeys[key]) rows.push([key, defaults[key], nowIso_()]); });
  if (rows.length) sh.getRange(sh.getLastRow() + 1, 1, rows.length, 3).setValues(rows);
}

function readRowsFromSheet_(sh) {
  var values = sh.getDataRange().getValues();
  if (values.length < 2) return [];
  return values.slice(1).filter(function (r) { return r.some(function (v) { return v !== ''; }); }).map(function (r) { var o = {}; values[0].forEach(function (h, i) { o[h] = sheetCellValue_(r[i], String(h)); }); return o; });
}

function seedQuestions_(ss) {
  var sh = ss.getSheetByName('Questions');
  var existingRows = readRowsFromSheet_(sh);
  var existingIds = {};
  existingRows.forEach(function (r) { existingIds[String(r.question_id)] = true; });
  var missing = getSeedQuestions_().filter(function (q) { return !existingIds[String(q.id)]; });
  var rows = missing.map(function (q) {
    return [q.id, q.round, q.spare, 'DRAFT', q.difficulty, q.text, q.options[0], q.options[1], q.options[2], q.options[3], q.correct, q.explanation, q.source, nowIso_(), nowIso_()];
  });
  if (rows.length) sh.getRange(sh.getLastRow() + 1, 1, rows.length, SCHEMAS.Questions.length).setValues(rows);
}
function getSeedQuestions_() {
  return [
  {
    "id": "R1-Q01",
    "round": 1,
    "text": "Ngày thành lập Đoàn TNCS Hồ Chí Minh được xác định là ngày nào?",
    "options": [
      "26/3/1930",
      "26/3/1932",
      "26/3/1931",
      "26/3/1933"
    ],
    "correct": 3,
    "difficulty": "RECOGNITION",
    "explanation": "Ngày 26/3/1931 được xác định là ngày thành lập Đoàn TNCS Hồ Chí Minh.",
    "source": "Tư liệu lịch sử chính thức của Trung ương Đoàn."
  },
  {
    "id": "R1-Q02",
    "round": 1,
    "text": "Đại hội Đoàn toàn quốc lần thứ mấy quyết định lấy ngày 26/3/1931 làm ngày thành lập Đoàn hằng năm?",
    "options": [
      "Đại hội lần thứ III",
      "Đại hội lần thứ I",
      "Đại hội lần thứ II",
      "Đại hội lần thứ IV"
    ],
    "correct": 1,
    "difficulty": "UNDERSTANDING",
    "explanation": "Đại hội Đoàn toàn quốc lần thứ III năm 1961 thống nhất lấy ngày 26/3/1931 làm ngày thành lập Đoàn hằng năm.",
    "source": "Tư liệu lịch sử các kỳ Đại hội Đoàn toàn quốc."
  },
  {
    "id": "R1-Q03",
    "round": 1,
    "text": "Năm 2027 là kỷ niệm bao nhiêu năm Ngày thành lập Đoàn?",
    "options": [
      "94 năm",
      "95 năm",
      "97 năm",
      "96 năm"
    ],
    "correct": 4,
    "difficulty": "RECOGNITION",
    "explanation": "2027 trừ 1931 bằng 96 năm.",
    "source": "Mốc ngày thành lập Đoàn 26/3/1931."
  },
  {
    "id": "R1-Q04",
    "round": 1,
    "text": "Bài ca chính thức của Đoàn TNCS Hồ Chí Minh là bài nào?",
    "options": [
      "Tiến quân ca",
      "Thanh niên làm theo lời Bác",
      "Lên đàng",
      "Tuổi trẻ thế hệ Bác Hồ"
    ],
    "correct": 2,
    "difficulty": "RECOGNITION",
    "explanation": "Bài ca chính thức của Đoàn là Thanh niên làm theo lời Bác, nhạc và lời Hoàng Hòa.",
    "source": "Tư liệu Trung ương Đoàn về bài ca chính thức của Đoàn."
  },
  {
    "id": "R1-Q05",
    "round": 1,
    "text": "Ai là người sáng lập, lãnh đạo và rèn luyện tổ chức Đoàn?",
    "options": [
      "Chủ tịch Hồ Chí Minh",
      "Trần Phú",
      "Lê Hồng Phong",
      "Nguyễn Văn Cừ"
    ],
    "correct": 1,
    "difficulty": "RECOGNITION",
    "explanation": "Chủ tịch Hồ Chí Minh là người sáng lập, lãnh đạo và rèn luyện tổ chức Đoàn.",
    "source": "Lịch sử Đoàn TNCS Hồ Chí Minh."
  },
  {
    "id": "R1-Q06",
    "round": 1,
    "text": "Từ tháng 12/1976, tổ chức Đoàn mang tên gọi nào?",
    "options": [
      "Đoàn Thanh niên Lao động Việt Nam",
      "Đoàn Thanh niên Cứu quốc Việt Nam",
      "Đoàn TNCS Hồ Chí Minh",
      "Đoàn Thanh niên Dân chủ"
    ],
    "correct": 3,
    "difficulty": "RECOGNITION",
    "explanation": "Từ tháng 12/1976, tổ chức Đoàn mang tên Đoàn TNCS Hồ Chí Minh.",
    "source": "Tư liệu lịch sử đổi tên tổ chức Đoàn."
  },
  {
    "id": "R1-Q07",
    "round": 1,
    "text": "Trong giai đoạn 1956–1970, tổ chức Đoàn mang tên gọi nào?",
    "options": [
      "Đoàn Thanh niên Cứu quốc Việt Nam",
      "Đoàn Thanh niên Lao động Việt Nam",
      "Đoàn TNCS Hồ Chí Minh",
      "Đoàn Thanh niên Phản đế Đông Dương"
    ],
    "correct": 2,
    "difficulty": "RECOGNITION",
    "explanation": "Giai đoạn 1956–1970, tổ chức Đoàn mang tên Đoàn Thanh niên Lao động Việt Nam.",
    "source": "Tư liệu lịch sử đổi tên tổ chức Đoàn."
  },
  {
    "id": "R1-Q08",
    "round": 1,
    "text": "Tên gọi Đoàn Thanh niên Lao động Hồ Chí Minh được sử dụng trong giai đoạn nào?",
    "options": [
      "1931–1936",
      "1941–1956",
      "1956–1970",
      "1970–1976"
    ],
    "correct": 4,
    "difficulty": "RECOGNITION",
    "explanation": "Tên gọi này được sử dụng từ năm 1970 đến năm 1976.",
    "source": "Tư liệu lịch sử đổi tên tổ chức Đoàn."
  },
  {
    "id": "R1-Q09",
    "round": 1,
    "text": "Hội nghị Ban Chấp hành Trung ương Đảng lần thứ hai gắn với sự kiện ra đời tổ chức Đoàn diễn ra vào tháng nào năm 1931?",
    "options": [
      "Tháng 1",
      "Tháng 5",
      "Tháng 3",
      "Tháng 9"
    ],
    "correct": 3,
    "difficulty": "UNDERSTANDING",
    "explanation": "Hội nghị diễn ra từ ngày 20 đến ngày 26/3/1931.",
    "source": "Tư liệu lịch sử ngày thành lập Đoàn."
  },
  {
    "id": "R1-Q10",
    "round": 1,
    "text": "Hoạt động nào phù hợp nhất để giáo dục truyền thống Đoàn gắn với hành động thực tiễn?",
    "options": [
      "Ôn truyền thống kết hợp phần việc thiết thực vì cộng đồng",
      "Chỉ chụp ảnh lưu niệm",
      "Chỉ đăng lời chúc trên mạng",
      "Tổ chức hoạt động không có mục tiêu"
    ],
    "correct": 1,
    "difficulty": "APPLICATION",
    "explanation": "Giáo dục truyền thống cần gắn với hành động thiết thực, có ích cho cộng đồng.",
    "source": "Nội dung giáo dục truyền thống và phong trào thanh niên."
  },
  {
    "id": "R2-Q11",
    "round": 2,
    "text": "Chủ tịch Hồ Chí Minh sinh ngày, tháng, năm nào?",
    "options": [
      "19/5/1889",
      "19/5/1890",
      "19/5/1891",
      "19/5/1892"
    ],
    "correct": 2,
    "difficulty": "RECOGNITION",
    "explanation": "Chủ tịch Hồ Chí Minh sinh ngày 19/5/1890.",
    "source": "Hồ sơ tiểu sử Chủ tịch Hồ Chí Minh."
  },
  {
    "id": "R2-Q12",
    "round": 2,
    "text": "Tên khai sinh của Chủ tịch Hồ Chí Minh là gì?",
    "options": [
      "Nguyễn Tất Thành",
      "Nguyễn Ái Quốc",
      "Nguyễn Văn Thành",
      "Nguyễn Sinh Cung"
    ],
    "correct": 4,
    "difficulty": "RECOGNITION",
    "explanation": "Tên khai sinh của Người là Nguyễn Sinh Cung.",
    "source": "Hồ sơ tiểu sử Chủ tịch Hồ Chí Minh."
  },
  {
    "id": "R2-Q13",
    "round": 2,
    "text": "Khi ra đi tìm đường cứu nước năm 1911, Nguyễn Tất Thành sử dụng tên gọi nào?",
    "options": [
      "Văn Ba",
      "Nguyễn Ái Quốc",
      "Nguyễn Sinh Cung",
      "Nguyễn Văn Thành"
    ],
    "correct": 1,
    "difficulty": "RECOGNITION",
    "explanation": "Người sử dụng tên Văn Ba khi làm việc trên tàu rời Bến Nhà Rồng.",
    "source": "Tư liệu Bảo tàng Hồ Chí Minh về ngày 5/6/1911."
  },
  {
    "id": "R2-Q14",
    "round": 2,
    "text": "Ngày 05/6/1911 gắn với sự kiện lịch sử nào?",
    "options": [
      "Thành lập Đảng Cộng sản Việt Nam",
      "Thành lập Hội Việt Nam Cách mạng Thanh niên",
      "Rời Bến Nhà Rồng ra đi tìm đường cứu nước",
      "Gửi Yêu sách của nhân dân An Nam"
    ],
    "correct": 3,
    "difficulty": "RECOGNITION",
    "explanation": "Ngày 5/6/1911, Nguyễn Tất Thành rời Bến Nhà Rồng ra đi tìm đường cứu nước.",
    "source": "Tư liệu Bảo tàng Hồ Chí Minh."
  },
  {
    "id": "R2-Q15",
    "round": 2,
    "text": "Tháng 6/1925, Nguyễn Ái Quốc thành lập tổ chức nào tại Quảng Châu?",
    "options": [
      "Đảng Cộng sản Việt Nam",
      "Mặt trận Việt Minh",
      "Hội Liên hiệp Quốc dân Việt Nam",
      "Hội Việt Nam Cách mạng Thanh niên"
    ],
    "correct": 4,
    "difficulty": "RECOGNITION",
    "explanation": "Hội Việt Nam Cách mạng Thanh niên được thành lập tại Quảng Châu tháng 6/1925.",
    "source": "Tư liệu lịch sử Đảng và phong trào cách mạng Việt Nam."
  },
  {
    "id": "R2-Q16",
    "round": 2,
    "text": "Báo Thanh Niên ra số đầu tiên vào ngày nào?",
    "options": [
      "03/02/1930",
      "21/6/1925",
      "26/3/1931",
      "19/5/1925"
    ],
    "correct": 2,
    "difficulty": "RECOGNITION",
    "explanation": "Báo Thanh Niên ra số đầu tiên ngày 21/6/1925.",
    "source": "Tư liệu lịch sử báo chí cách mạng Việt Nam."
  },
  {
    "id": "R2-Q17",
    "round": 2,
    "text": "Tác phẩm nào tập hợp các bài giảng của Nguyễn Ái Quốc tại các lớp huấn luyện cán bộ ở Quảng Châu?",
    "options": [
      "Nhật ký trong tù",
      "Bản án chế độ thực dân Pháp",
      "Đường Kách mệnh",
      "Tuyên ngôn Độc lập"
    ],
    "correct": 3,
    "difficulty": "UNDERSTANDING",
    "explanation": "Đường Kách mệnh tập hợp các bài giảng tại lớp huấn luyện cán bộ cách mạng.",
    "source": "Tư liệu về tác phẩm Đường Kách mệnh."
  },
  {
    "id": "R2-Q18",
    "round": 2,
    "text": "Lời dạy “Thanh niên là người chủ tương lai của nước nhà” nhấn mạnh điều gì?",
    "options": [
      "Vai trò và trách nhiệm của thế hệ trẻ đối với tương lai đất nước",
      "Thanh niên chỉ có trách nhiệm với bản thân",
      "Thanh niên không cần tham gia xây dựng xã hội",
      "Thanh niên chỉ cần vui chơi"
    ],
    "correct": 1,
    "difficulty": "UNDERSTANDING",
    "explanation": "Lời dạy nhấn mạnh vai trò và trách nhiệm của thanh niên đối với tương lai đất nước.",
    "source": "Tư tưởng Hồ Chí Minh về thanh niên."
  },
  {
    "id": "R2-Q19",
    "round": 2,
    "text": "Theo tư tưởng Hồ Chí Minh, thanh niên cần rèn luyện điều gì?",
    "options": [
      "Chỉ quan tâm thành tích cá nhân",
      "Đạo đức, tri thức, năng lực và tinh thần cống hiến",
      "Chỉ học lý thuyết",
      "Chờ trưởng thành mới rèn luyện"
    ],
    "correct": 2,
    "difficulty": "UNDERSTANDING",
    "explanation": "Thanh niên cần rèn luyện toàn diện về đạo đức, tri thức, năng lực và tinh thần cống hiến.",
    "source": "Tư tưởng Hồ Chí Minh về giáo dục, bồi dưỡng thanh niên."
  },
  {
    "id": "R2-Q20",
    "round": 2,
    "text": "Tinh thần “Đâu cần thanh niên có, việc gì khó có thanh niên” thể hiện phẩm chất nào?",
    "options": [
      "Chỉ chọn việc dễ",
      "Chỉ làm việc khi được khen thưởng",
      "Tránh nhiệm vụ cộng đồng",
      "Xung kích, tình nguyện, không ngại khó"
    ],
    "correct": 4,
    "difficulty": "APPLICATION",
    "explanation": "Câu nói thể hiện tinh thần xung kích, tình nguyện, sẵn sàng đảm nhận việc khó.",
    "source": "Truyền thống và phong trào thanh niên Việt Nam."
  },
  {
    "id": "R3-Q21",
    "round": 3,
    "text": "Đoàn TNCS Hồ Chí Minh là tổ chức chính trị – xã hội của lực lượng nào?",
    "options": [
      "Thiếu nhi",
      "Người cao tuổi",
      "Tất cả công dân không phân biệt",
      "Thanh niên Việt Nam tiên tiến"
    ],
    "correct": 4,
    "difficulty": "RECOGNITION",
    "explanation": "Đoàn là tổ chức chính trị – xã hội của thanh niên Việt Nam tiên tiến.",
    "source": "Điều lệ Đoàn; cần đối chiếu bản sửa đổi khóa XIII trước khi duyệt."
  },
  {
    "id": "R3-Q22",
    "round": 3,
    "text": "Đoàn TNCS Hồ Chí Minh tổ chức và hoạt động theo nguyên tắc nào?",
    "options": [
      "Tự do cá nhân tuyệt đối",
      "Tập trung dân chủ",
      "Thỏa thuận cá nhân",
      "Luân phiên ngẫu nhiên"
    ],
    "correct": 2,
    "difficulty": "RECOGNITION",
    "explanation": "Tập trung dân chủ là nguyên tắc tổ chức và hoạt động của Đoàn.",
    "source": "Điều lệ Đoàn; cần đối chiếu bản sửa đổi khóa XIII trước khi duyệt."
  },
  {
    "id": "R3-Q23",
    "round": 3,
    "text": "Nội dung nào thể hiện trách nhiệm cơ bản của đoàn viên?",
    "options": [
      "Tích cực học tập, lao động, rèn luyện và tham gia hoạt động xã hội",
      "Chỉ tham gia hoạt động vui chơi",
      "Chỉ thực hiện việc cá nhân",
      "Không cần quan tâm hoạt động Chi đoàn"
    ],
    "correct": 1,
    "difficulty": "UNDERSTANDING",
    "explanation": "Đoàn viên cần tích cực học tập, lao động, rèn luyện và tham gia hoạt động xã hội.",
    "source": "Điều lệ Đoàn; cần đối chiếu bản sửa đổi khóa XIII trước khi duyệt."
  },
  {
    "id": "R3-Q24",
    "round": 3,
    "text": "Đoàn viên có quyền nào sau đây?",
    "options": [
      "Tự ý thay đổi Điều lệ",
      "Tự quyết định kết nạp đoàn viên",
      "Ứng cử, đề cử và bầu cử cơ quan lãnh đạo Đoàn theo quy định",
      "Miễn thực hiện nghị quyết"
    ],
    "correct": 3,
    "difficulty": "UNDERSTANDING",
    "explanation": "Đoàn viên có quyền ứng cử, đề cử và bầu cử theo quy định của Điều lệ.",
    "source": "Điều lệ Đoàn; cần đối chiếu bản sửa đổi khóa XIII trước khi duyệt."
  },
  {
    "id": "R3-Q25",
    "round": 3,
    "text": "Chi đoàn có vai trò nào trong hệ thống tổ chức Đoàn?",
    "options": [
      "Là cơ quan lãnh đạo cao nhất",
      "Là tổ chức tế bào của Đoàn",
      "Là cơ quan chuyên trách cấp Trung ương",
      "Không thuộc hệ thống Đoàn"
    ],
    "correct": 2,
    "difficulty": "RECOGNITION",
    "explanation": "Chi đoàn là tổ chức tế bào của Đoàn.",
    "source": "Điều lệ Đoàn; cần đối chiếu bản sửa đổi khóa XIII trước khi duyệt."
  },
  {
    "id": "R3-Q26",
    "round": 3,
    "text": "Cơ quan lãnh đạo cao nhất của Đoàn TNCS Hồ Chí Minh là gì?",
    "options": [
      "Ban Chấp hành Chi đoàn",
      "Ban Thường vụ Đoàn cơ sở",
      "Một cá nhân đoàn viên",
      "Đại hội đại biểu toàn quốc"
    ],
    "correct": 4,
    "difficulty": "RECOGNITION",
    "explanation": "Đại hội đại biểu toàn quốc là cơ quan lãnh đạo cao nhất của Đoàn.",
    "source": "Điều lệ Đoàn; cần đối chiếu bản sửa đổi khóa XIII trước khi duyệt."
  },
  {
    "id": "R3-Q27",
    "round": 3,
    "text": "Trong sinh hoạt Đoàn, đoàn viên nên thực hiện trách nhiệm nào?",
    "options": [
      "Tự ý bỏ sinh hoạt không lý do",
      "Không cần lắng nghe tập thể",
      "Chủ động tham gia, đóng góp ý kiến và chấp hành nghị quyết",
      "Chỉ tham gia khi có khen thưởng"
    ],
    "correct": 3,
    "difficulty": "UNDERSTANDING",
    "explanation": "Đoàn viên cần chủ động sinh hoạt, tham gia xây dựng tổ chức và chấp hành nghị quyết.",
    "source": "Điều lệ Đoàn và quy định sinh hoạt Đoàn."
  },
  {
    "id": "R3-Q28",
    "round": 3,
    "text": "Khi có ý kiến khác với tập thể trong buổi sinh hoạt, đoàn viên nên làm gì?",
    "options": [
      "Trình bày thẳng thắn, có căn cứ và tôn trọng tập thể",
      "Công kích người có ý kiến khác",
      "Bỏ về giữa cuộc họp",
      "Tự ý tổ chức hoạt động riêng"
    ],
    "correct": 1,
    "difficulty": "APPLICATION",
    "explanation": "Dân chủ, tôn trọng tập thể và góp ý xây dựng là biểu hiện của đoàn viên có trách nhiệm.",
    "source": "Nguyên tắc tập trung dân chủ và văn hóa sinh hoạt Đoàn."
  },
  {
    "id": "R3-Q29",
    "round": 3,
    "text": "Khi Chi đoàn tổ chức hoạt động tình nguyện, đoàn viên cần làm gì?",
    "options": [
      "Chỉ chụp ảnh",
      "Chờ người khác làm thay",
      "Chỉ tham gia nếu có giải thưởng",
      "Chủ động nhận nhiệm vụ và phối hợp hoàn thành"
    ],
    "correct": 4,
    "difficulty": "APPLICATION",
    "explanation": "Đoàn viên cần chủ động nhận nhiệm vụ, phối hợp và hoàn thành công việc.",
    "source": "Trách nhiệm đoàn viên trong hoạt động thực tiễn."
  },
  {
    "id": "R3-Q30",
    "round": 3,
    "text": "Việc chấp hành Điều lệ và nghị quyết của Đoàn góp phần trực tiếp vào điều gì?",
    "options": [
      "Tăng thành tích cá nhân đơn lẻ",
      "Giảm trách nhiệm của tổ chức",
      "Giữ vững kỷ luật, đoàn kết và thống nhất trong tổ chức",
      "Thay thế sinh hoạt Chi đoàn"
    ],
    "correct": 3,
    "difficulty": "UNDERSTANDING",
    "explanation": "Chấp hành Điều lệ, nghị quyết góp phần giữ vững kỷ luật, đoàn kết và thống nhất.",
    "source": "Điều lệ Đoàn và nguyên tắc tổ chức hoạt động."
  },
  {
    "id": "R4-Q31",
    "round": 4,
    "text": "Đại hội Đoàn toàn quốc lần thứ XIII diễn ra trong nhiệm kỳ nào?",
    "options": [
      "2026–2031",
      "2021–2026",
      "2022–2027",
      "2027–2032"
    ],
    "correct": 1,
    "difficulty": "RECOGNITION",
    "explanation": "Đại hội Đoàn toàn quốc lần thứ XIII xác định nhiệm kỳ 2026–2031.",
    "source": "Nghị quyết Đại hội Đoàn toàn quốc lần thứ XIII."
  },
  {
    "id": "R4-Q32",
    "round": 4,
    "text": "Khẩu hiệu hành động của Đại hội Đoàn toàn quốc lần thứ XIII là gì?",
    "options": [
      "Thanh niên Việt Nam đoàn kết, sáng tạo và phát triển",
      "Tuổi trẻ Việt Nam học tập và làm theo lời Bác",
      "Bản lĩnh tự cường – Tiên phong sáng tạo – Khát vọng cống hiến – Làm chủ tương lai",
      "Thanh niên Việt Nam xung kích, tình nguyện vì cộng đồng"
    ],
    "correct": 3,
    "difficulty": "RECOGNITION",
    "explanation": "Đây là khẩu hiệu hành động của Đại hội Đoàn toàn quốc lần thứ XIII.",
    "source": "Nghị quyết Đại hội Đoàn toàn quốc lần thứ XIII."
  },
  {
    "id": "R4-Q33",
    "round": 4,
    "text": "Một thế hệ thanh niên phát triển toàn diện cần có phẩm chất nào?",
    "options": [
      "Chỉ cần trình độ học vấn cao",
      "Chỉ cần kỹ năng sử dụng công nghệ",
      "Chỉ tập trung lợi ích cá nhân",
      "Lý tưởng cách mạng, lòng yêu nước, bản lĩnh, đạo đức, tri thức và thể chất"
    ],
    "correct": 4,
    "difficulty": "UNDERSTANDING",
    "explanation": "Thanh niên cần phát triển toàn diện về lý tưởng, đạo đức, tri thức, thể chất và bản sắc văn hóa.",
    "source": "Nghị quyết Đại hội Đoàn toàn quốc lần thứ XIII."
  },
  {
    "id": "R4-Q34",
    "round": 4,
    "text": "Một hướng tiên phong quan trọng của thanh niên trong thời đại mới là gì?",
    "options": [
      "Tránh tiếp cận khoa học công nghệ",
      "Khoa học công nghệ, đổi mới sáng tạo và chuyển đổi số",
      "Hạn chế sáng tạo",
      "Không tham gia chuyển đổi số"
    ],
    "correct": 2,
    "difficulty": "RECOGNITION",
    "explanation": "Khoa học công nghệ, đổi mới sáng tạo và chuyển đổi số là hướng tiên phong quan trọng.",
    "source": "Nghị quyết Đại hội Đoàn toàn quốc lần thứ XIII."
  },
  {
    "id": "R4-Q35",
    "round": 4,
    "text": "Tinh thần tiên phong trong bảo vệ môi trường thể hiện qua định hướng nào?",
    "options": [
      "Khai thác tài nguyên không kiểm soát",
      "Chỉ quan tâm lợi ích trước mắt",
      "Chuyển đổi xanh và phát triển bền vững",
      "Không cần tham gia bảo vệ môi trường"
    ],
    "correct": 3,
    "difficulty": "UNDERSTANDING",
    "explanation": "Thanh niên cần tiên phong trong chuyển đổi xanh và phát triển bền vững.",
    "source": "Định hướng công tác Đoàn và phát triển thanh niên nhiệm kỳ 2026–2031."
  },
  {
    "id": "R4-Q36",
    "round": 4,
    "text": "Thanh niên cần phát huy vai trò xung kích trong những lĩnh vực nào?",
    "options": [
      "Phát triển kinh tế – xã hội, quốc phòng – an ninh và hội nhập quốc tế",
      "Chỉ văn nghệ và thể thao",
      "Chỉ hoạt động cá nhân",
      "Chỉ vui chơi giải trí"
    ],
    "correct": 1,
    "difficulty": "UNDERSTANDING",
    "explanation": "Thanh niên phát huy vai trò trong xây dựng, phát triển và bảo vệ Tổ quốc.",
    "source": "Nghị quyết Đại hội Đoàn toàn quốc lần thứ XIII."
  },
  {
    "id": "R4-Q37",
    "round": 4,
    "text": "Khi hỗ trợ người dân sử dụng dịch vụ công trực tuyến, đoàn viên nên làm gì?",
    "options": [
      "Xin mật khẩu và mã OTP để thao tác thay",
      "Đăng thông tin cá nhân của người dân lên mạng",
      "Thu thập dữ liệu cho mục đích riêng",
      "Hướng dẫn tận tình và bảo vệ thông tin cá nhân"
    ],
    "correct": 4,
    "difficulty": "APPLICATION",
    "explanation": "Hỗ trợ chuyển đổi số cần bảo vệ thông tin cá nhân, không yêu cầu người dân tiết lộ mật khẩu hoặc mã OTP.",
    "source": "Nguyên tắc an toàn thông tin và bảo vệ dữ liệu cá nhân."
  },
  {
    "id": "R4-Q38",
    "round": 4,
    "text": "Khi gặp thông tin chưa kiểm chứng trên mạng xã hội, đoàn viên nên làm gì?",
    "options": [
      "Chia sẻ ngay để lan truyền",
      "Kiểm tra nguồn tin chính thống trước khi chia sẻ",
      "Công kích người đăng",
      "Tự ý sửa nội dung"
    ],
    "correct": 2,
    "difficulty": "APPLICATION",
    "explanation": "Đoàn viên cần kiểm chứng thông tin trước khi chia sẻ, tránh phát tán tin sai lệch.",
    "source": "Kỹ năng số và trách nhiệm công dân trên môi trường mạng."
  },
  {
    "id": "R4-Q39",
    "round": 4,
    "text": "Hoạt động nào thiết thực để xây dựng môi trường xanh – sạch – đẹp tại địa phương?",
    "options": [
      "Chỉ chụp ảnh tuyên truyền",
      "Chỉ phát động trên mạng",
      "Không phối hợp với người dân",
      "Vệ sinh đường làng, thu gom và phân loại rác, duy trì hoạt động"
    ],
    "correct": 4,
    "difficulty": "APPLICATION",
    "explanation": "Bảo vệ môi trường cần có hoạt động thực chất, liên tục và có sự tham gia cộng đồng.",
    "source": "Phong trào Thanh niên tình nguyện và bảo vệ môi trường."
  },
  {
    "id": "R4-Q40",
    "round": 4,
    "text": "Khi xây dựng công trình thanh niên tại địa phương, phương án nào hiệu quả nhất?",
    "options": [
      "Khảo sát nhu cầu, phối hợp, phân công và đánh giá kết quả",
      "Không cần khảo sát",
      "Chỉ chọn việc dễ chụp ảnh",
      "Không xác định người thụ hưởng"
    ],
    "correct": 1,
    "difficulty": "APPLICATION",
    "explanation": "Công trình thanh niên cần xuất phát từ nhu cầu thực tế, có kế hoạch và đánh giá hiệu quả.",
    "source": "Kỹ năng tổ chức hoạt động Đoàn tại cơ sở."
  },
  {
    "id": "R1-SP01",
    "round": 1,
    "spare": true,
    "text": "Trong giai đoạn 1939–1941, tổ chức Đoàn mang tên gọi nào?",
    "options": [
      "Đoàn Thanh niên Cứu quốc Việt Nam",
      "Đoàn Thanh niên Lao động Việt Nam",
      "Đoàn TNCS Hồ Chí Minh",
      "Đoàn Thanh niên Phản đế Đông Dương"
    ],
    "correct": 4,
    "difficulty": "RECOGNITION",
    "explanation": "Trong giai đoạn 1939–1941, tổ chức Đoàn mang tên Đoàn Thanh niên Phản đế Đông Dương.",
    "source": "Tư liệu lịch sử đổi tên tổ chức Đoàn."
  },
  {
    "id": "R1-SP02",
    "round": 1,
    "spare": true,
    "text": "Anh hùng liệt sĩ Lý Tự Trọng hy sinh vào ngày nào?",
    "options": [
      "26/3/1931",
      "21/11/1931",
      "17/4/1931",
      "02/9/1945"
    ],
    "correct": 2,
    "difficulty": "RECOGNITION",
    "explanation": "Đồng chí Lý Tự Trọng hy sinh ngày 21/11/1931.",
    "source": "Tư liệu lịch sử Đoàn và tiểu sử Lý Tự Trọng."
  },
  {
    "id": "R2-SP01",
    "round": 2,
    "spare": true,
    "text": "Trụ sở Tổng bộ Hội Việt Nam Cách mạng Thanh niên được đặt tại thành phố nào?",
    "options": [
      "Quảng Châu",
      "Hà Nội",
      "Huế",
      "Paris"
    ],
    "correct": 1,
    "difficulty": "RECOGNITION",
    "explanation": "Tổng bộ Hội Việt Nam Cách mạng Thanh niên đặt tại Quảng Châu, Trung Quốc.",
    "source": "Tư liệu lịch sử Hội Việt Nam Cách mạng Thanh niên."
  },
  {
    "id": "R2-SP02",
    "round": 2,
    "spare": true,
    "text": "Tác phẩm Đường Kách mệnh có ý nghĩa nổi bật nào?",
    "options": [
      "Hướng dẫn hoạt động kinh doanh",
      "Giới thiệu khoa học tự nhiên",
      "Chuẩn bị về lý luận, tư tưởng và tổ chức cho cách mạng Việt Nam",
      "Tổng kết nghệ thuật sân khấu"
    ],
    "correct": 3,
    "difficulty": "UNDERSTANDING",
    "explanation": "Tác phẩm góp phần truyền bá lý luận cách mạng và chuẩn bị lực lượng cán bộ.",
    "source": "Tư liệu về tác phẩm Đường Kách mệnh."
  },
  {
    "id": "R3-SP01",
    "round": 3,
    "spare": true,
    "text": "Đoàn viên có thể đề nghị tổ chức Đoàn thực hiện trách nhiệm nào?",
    "options": [
      "Đại diện, bảo vệ quyền và lợi ích hợp pháp, chính đáng theo quy định",
      "Tự ý thay đổi Điều lệ",
      "Miễn chấp hành mọi nghị quyết",
      "Tự quyết định nhân sự tổ chức"
    ],
    "correct": 1,
    "difficulty": "UNDERSTANDING",
    "explanation": "Đoàn viên có quyền đề nghị tổ chức bảo vệ quyền và lợi ích hợp pháp, chính đáng theo Điều lệ.",
    "source": "Điều lệ Đoàn; cần đối chiếu bản sửa đổi khóa XIII trước khi duyệt."
  },
  {
    "id": "R3-SP02",
    "round": 3,
    "spare": true,
    "text": "Khi tham gia hoạt động Đoàn tại nơi cư trú, đoàn viên cần thực hiện theo nguyên tắc nào?",
    "options": [
      "Tự ý bỏ qua tổ chức đang sinh hoạt",
      "Thực hiện theo quy định và phối hợp với tổ chức Đoàn tại nơi cư trú",
      "Không cần thông tin cho tổ chức Đoàn",
      "Chỉ tham gia khi được khen thưởng"
    ],
    "correct": 2,
    "difficulty": "UNDERSTANDING",
    "explanation": "Việc tham gia hoạt động tại nơi cư trú cần thực hiện theo quy định của tổ chức Đoàn.",
    "source": "Điều lệ và hướng dẫn công tác đoàn viên; cần đối chiếu bản hiện hành."
  },
  {
    "id": "R4-SP01",
    "round": 4,
    "spare": true,
    "text": "Đại hội Đoàn toàn quốc lần thứ XIII diễn ra trong hai ngày nào?",
    "options": [
      "24–25/3/2026",
      "24–25/6/2026",
      "24–25/6/2025",
      "24–25/7/2026"
    ],
    "correct": 2,
    "difficulty": "RECOGNITION",
    "explanation": "Đại hội Đoàn toàn quốc lần thứ XIII diễn ra ngày 24–25/6/2026.",
    "source": "Thông tin chính thức về Đại hội Đoàn toàn quốc lần thứ XIII."
  },
  {
    "id": "R4-SP02",
    "round": 4,
    "spare": true,
    "text": "Ban Chấp hành Trung ương Đoàn khóa XIII, nhiệm kỳ 2026–2031 được Đại hội bầu với số lượng bao nhiêu ủy viên?",
    "options": [
      "100 đồng chí",
      "110 đồng chí",
      "119 đồng chí",
      "115 đồng chí"
    ],
    "correct": 3,
    "difficulty": "RECOGNITION",
    "explanation": "Đại hội bầu 119 ủy viên Ban Chấp hành Trung ương Đoàn khóa XIII.",
    "source": "Thông tin chính thức về kết quả Đại hội Đoàn toàn quốc lần thứ XIII."
  }
];
}

function buildAttemptPayload_(a) {
  var ids = JSON.parse(a.question_ids_json || '[]'), orders = JSON.parse(a.option_orders_json || '[]'), rows = readRows_('Questions'), map = {};
  rows.forEach(function (q) { map[q.question_id] = q; });
  var questions = ids.map(function (id, i) {
    var q = map[id];
    return { questionId: id, questionText: q.question_text, options: orders[i].map(function (idx) { return [q.option_a, q.option_b, q.option_c, q.option_d][idx]; }) };
  });
  var prediction = readRows_('Predictions').filter(function (p) { return p.participant_id === a.participant_id && Number(p.round_no) === Number(a.round_no) && !bool_(p.locked) && String(p.predicted_perfect_count) !== ''; })[0];
  return {
    attemptId: a.attempt_id, roundNo: Number(a.round_no), deadlineAt: a.deadline_at,
    durationSeconds: Math.max(0, Math.floor((new Date(a.deadline_at).getTime() - new Date(a.started_at).getTime()) / 1000)),
    questionCount: ids.length, maxScore: 100, scorePerCorrect: ids.length ? (100 / ids.length) : 0,
    questions: questions, savedAnswers: parseAnswers_(a.answers_json, ids.length),
    savedPrediction: prediction ? Number(prediction.predicted_perfect_count) : null,
    predictionUpdatedAt: prediction ? prediction.updated_at : '',
    answersUpdatedAt: a.answers_updated_at || '', answersRevision: Number(a.answers_revision || 0),
    maxPredictionCount: getActiveParticipantCount_(),
    serverNow: nowIso_()
  };
}

function parseAnswers_(raw, expectedCount) {
  expectedCount = Number(expectedCount) || 10;
  try {
    var parsed = JSON.parse(String(raw || '[]'));
    if (!Array.isArray(parsed) || parsed.length !== expectedCount) return Array(expectedCount).fill(null);
    return parsed.map(function (v) { return v === null || v === '' || v === undefined ? null : ([0,1,2,3].indexOf(Number(v)) >= 0 ? Number(v) : null); });
  } catch (e) { return Array(expectedCount).fill(null); }
}

function getCurrentlyOpenRoundNo_() { var now = Date.now(); var rows = readRows_('Rounds').filter(function (r) { return r.status === 'OPEN' && now >= new Date(r.scheduled_at).getTime() && now < new Date(r.end_at || '').getTime(); }).sort(function (a, b) { return Number(a.round_no) - Number(b.round_no); }); return rows.length ? Number(rows[0].round_no) : null; }
function getRoundQuestionCount_(round) {
  var n = Number(round && round.question_count);
  if (!Number.isInteger(n) || n < APP.MIN_QUESTIONS_PER_ROUND || n > APP.MAX_QUESTIONS_PER_ROUND) return APP.DEFAULT_QUESTIONS_PER_ROUND;
  return n;
}

function getPrivacyConfig_() {
  try { return JSON.parse(getSetting_('PRIVACY_CONFIG_JSON') || '{}'); }
  catch (e) { return {}; }
}

function getParticipantCurrentConsent_(participantId, noticeVersion) {
  var version = String(noticeVersion || getSetting_('PRIVACY_NOTICE_VERSION') || '');
  if (!version) return null;
  var rows = readRows_('ParticipantConsents');
  var consent = rows.filter(function (c) { return String(c.participant_id) === String(participantId) && String(c.notice_version) === version && c.status !== 'REVOKED'; })
    .sort(function (a, b) { return String(b.consent_at || '').localeCompare(String(a.consent_at || '')); })[0];
  if (consent) return consent;
  // Legacy fallback supports a safe one-time backfill if a migration was interrupted.
  var p = findById_('Participants', 'participant_id', participantId);
  if (p && p.privacy_consent_at && String(p.privacy_notice_version || '') === version) {
    return recordParticipantConsent_(participantId, version, 'LEGACY_CONSENT_BACKFILL', String(p.privacy_consent_at));
  }
  return null;
}
function recordParticipantConsent_(participantId, noticeVersion, source, consentAt) {
  var version = String(noticeVersion || '').trim();
  if (!participantId || !version) throw new Error('Thiếu mã thí sinh hoặc phiên bản thông báo quyền riêng tư.');
  var now = consentAt || nowIso_();
  var rows = readRows_('ParticipantConsents');
  var existing = rows.filter(function (c) { return String(c.participant_id) === String(participantId) && String(c.notice_version) === version; })[0];
  var saved = {
    consent_id: existing ? existing.consent_id : 'PC-' + Utilities.getUuid().replace(/-/g, '').substring(0, 18).toUpperCase(),
    participant_id: String(participantId), notice_version: version, consent_at: existing && existing.status !== 'REVOKED' ? (existing.consent_at || now) : now,
    source: source || (existing && existing.source) || 'UNKNOWN', status: 'ACTIVE',
    created_at: existing ? (existing.created_at || now) : now, updated_at: now
  };
  if (existing) updateById_('ParticipantConsents', 'consent_id', existing.consent_id, saved);
  else appendObject_('ParticipantConsents', saved);
  // Legacy mirror is retained for older reports; authoritative consent is the scoped row above.
  var participant = findById_('Participants', 'participant_id', participantId);
  if (participant) updateById_('Participants', 'participant_id', participantId, { privacy_consent_at: now, privacy_notice_version: version });
  return saved;
}
function backfillLegacyParticipantConsents_() {
  var version = String(getSetting_('PRIVACY_NOTICE_VERSION') || '');
  if (!version) return { inserted: 0 };
  var existing = readRows_('ParticipantConsents'), index = {};
  existing.forEach(function (c) { index[String(c.participant_id) + '|' + String(c.notice_version)] = true; });
  var people = readRows_('Participants'), inserted = 0;
  people.forEach(function (p) {
    var key = String(p.participant_id) + '|' + version;
    if (!p.participant_id || !p.privacy_consent_at || String(p.privacy_notice_version || '') !== version || index[key]) return;
    appendObject_('ParticipantConsents', {
      consent_id: 'PC-' + Utilities.getUuid().replace(/-/g, '').substring(0, 18).toUpperCase(),
      participant_id: p.participant_id, notice_version: version, consent_at: p.privacy_consent_at,
      source: 'V391_LEGACY_BACKFILL', status: 'ACTIVE', created_at: p.privacy_consent_at, updated_at: nowIso_()
    });
    index[key] = true; inserted++;
  });
  return { inserted: inserted };
}

function getPublishedPrivacyNotice_() {
  // The published notice remains available for login/exam access after the registration window closes.
  // registrationWindowState_() is checked only by registrationParticipant() and public registration UI.
  if (getSetting_('PRIVACY_NOTICE_PUBLISHED') !== 'true') return null;
  var version = getSetting_('PRIVACY_NOTICE_VERSION');
  var row = readRows_('PrivacyNotices').filter(function (n) { return n.notice_version === version && n.status === 'PUBLISHED'; })[0];
  if (!row) return null;
  try {
    var notice = JSON.parse(row.notice_json);
    return {
      noticeVersion: notice.noticeVersion, publishedAt: notice.publishedAt,
      controllerName: notice.controllerName, contactName: notice.contactName,
      contactPhone: notice.contactPhone, contactEmail: notice.contactEmail || '',
      purpose: notice.purpose, accessScope: notice.accessScope, storageInfo: notice.storageInfo,
      contactRetentionDays: Number(notice.contactRetentionDays), resultRetentionDays: Number(notice.resultRetentionDays),
      eventEndDate: notice.eventEndDate,
      dataCategories: ['Họ và tên','Ngày sinh','Đơn vị tham gia (chi đoàn/đơn vị)','Số điện thoại','Tên đăng nhập, mã băm mật khẩu và trạng thái xác thực tài khoản','Mã OTP dùng một lần trong quá trình xác thực (do Twilio Verify xử lý, không lưu dạng đọc được trong Google Sheets)','Mã định danh hồ sơ và nhật ký xác thực','Lượt thi, lựa chọn đáp án, điểm, thời gian và dự đoán','Thông tin chứng nhận nếu được cấp']
    };
  } catch (e) { return null; }
}

function cleanText_(value, max) { return String(value || '').replace(/\s+/g, ' ').trim().substring(0, max); }
function cleanMultilineText_(value, max) { return String(value || '').replace(/\r\n?/g, '\n').replace(/[\t ]+/g, ' ').replace(/[\u0000-\u0008\u000B\u000C\u000E-\u001F]/g, '').replace(/\n{3,}/g, '\n\n').trim().substring(0, max); }
function jsonOutput_(obj) { return ContentService.createTextOutput(JSON.stringify(obj)).setMimeType(ContentService.MimeType.JSON); }
function percentile_(sorted, p) { if (!sorted || !sorted.length) return null; var idx = Math.min(sorted.length - 1, Math.max(0, Math.ceil(sorted.length * p) - 1)); return sorted[idx]; }
function requireAdmin_(token) {
  var session = getSession_(token);
  var currentVersion = Number(PropertiesService.getScriptProperties().getProperty('ADMIN_SESSION_VERSION') || 1);
  if (!session || session.role !== 'ADMIN' || Number(session.version || 0) !== currentVersion) {
    throw new Error('Phien quan tri het han hoac da bi thu hoi. Vui long dang nhap lai.');
  }
  return session;
}
function requireParticipantIdentitySession_(token) {
  var s = getSession_(token);
  if (!s || s.role !== 'PARTICIPANT') throw new Error('Phiên thí sinh hết hạn. Vui lòng đăng nhập lại.');
  var p = findById_('Participants', 'participant_id', s.id);
  if (!p || p.status !== 'APPROVED' || p.account_status !== 'ACTIVE' || !p.phone_verified_at || !p.password_hash || Number(s.version || 0) !== Number(p.session_version || 1)) {
    throw new Error('Phiên thí sinh đã bị thay thế hoặc không còn hiệu lực. Vui lòng đăng nhập lại.');
  }
  return { id: s.id, version: Number(s.version || 0), session: s, participant: p };
}
function requireParticipantSession_(token) {
  var context = requireParticipantIdentitySession_(token);
  var notice = getPublishedPrivacyNotice_();
  if (!notice) throw new Error('Thông báo quyền riêng tư của cuộc thi hiện chưa được công bố. Vui lòng liên hệ Ban Tổ chức.');
  if (!getParticipantCurrentConsent_(context.id, notice.noticeVersion)) {
    throw new Error('Bạn cần đọc và xác nhận thông báo quyền riêng tư của cuộc thi hiện tại trước khi tiếp tục. Vui lòng đăng nhập lại để xác nhận.');
  }
  return context;
}
function participantAcceptCurrentPrivacyNotice(consentTicket, noticeVersion, accepted) {
  if (accepted !== true) throw new Error('Bạn cần xác nhận đã đọc và đồng ý với thông báo quyền riêng tư hiện hành.');
  var ticket = String(consentTicket || '').trim();
  var key = 'CONSENT_LOGIN:' + secretHash_(ticket, 'consent-login');
  var raw = CacheService.getScriptCache().get(key);
  if (!raw) throw new Error('Phiên xác nhận quyền riêng tư đã hết hạn. Vui lòng đăng nhập lại.');
  var payload = JSON.parse(raw);
  if (Date.now() - Number(payload.issuedAt || 0) > 600000) { CacheService.getScriptCache().remove(key); throw new Error('Phiên xác nhận quyền riêng tư đã hết hạn.'); }
  var notice = getPublishedPrivacyNotice_();
  if (!notice || String(notice.noticeVersion) !== String(noticeVersion || '') || String(payload.noticeVersion) !== String(notice.noticeVersion)) throw new Error('Thông báo quyền riêng tư đã thay đổi. Vui lòng đăng nhập lại.');
  var lock = LockService.getScriptLock(); lock.waitLock(30000);
  try {
    var p = findById_('Participants', 'participant_id', payload.participantId);
    if (!p || p.status !== 'APPROVED' || p.account_status !== 'ACTIVE' || !p.phone_verified_at || !p.password_hash) throw new Error('Tài khoản không còn đủ điều kiện đăng nhập.');
    var consent = recordParticipantConsent_(p.participant_id, notice.noticeVersion, 'PARTICIPANT_LOGIN_RECONSENT', nowIso_());
    var login = completeParticipantLoginLocked_(p, 'PARTICIPANT_LOGIN_AFTER_CONSENT');
    CacheService.getScriptCache().remove(key);
    audit_(p.participant_id, 'PARTICIPANT_ACCEPT_CONTEST_PRIVACY', 'PRIVACY', notice.noticeVersion, 'Thí sinh xác nhận thông báo quyền riêng tư của cuộc thi đang kích hoạt.');
    return { ok: true, token: login.token, sessionVersion: login.sessionVersion, cancelledAttemptIds: login.cancelledAttemptIds || [], participant: { participantId: p.participant_id, fullName: p.full_name, unit: p.unit, username: p.username || p.phone }, openRoundNo: getCurrentlyOpenRoundNo_(), noticeVersion: notice.noticeVersion, consentAt: consent.consent_at };
  } finally { lock.releaseLock(); }
}
function requireParticipant_(token) { return requireParticipantSession_(token).id; }
function assertAttemptSession_(attempt, context) {
  if (!attempt || !context || String(attempt.participant_id) !== String(context.id)) throw new Error('Luot thi khong thuoc phien dang nhap nay.');
  if (Number(attempt.session_version || 0) !== Number(context.version || 0)) throw new Error('Luot thi da bi huy do dang nhap tu phien moi. Hay bat dau lai tu cau 1.');
}
function appendFlag_(current, flag) {
  var values = String(current || '').split('|').filter(function (x) { return x; });
  if (values.indexOf(flag) < 0) values.push(flag);
  return values.join('|').substring(0, 500);
}
function writeExamEvent_(participantId, attemptId, roundNo, eventType, durationMs, detail, reviewStatus, eventId) {
  appendObject_('ExamEvents', {
    event_id: eventId || ('EV-' + Utilities.getUuid().replace(/-/g, '').substring(0, 16).toUpperCase()),
    participant_id: String(participantId || ''), attempt_id: String(attemptId || ''), round_no: Number(roundNo || 0),
    event_type: String(eventType || ''), event_at: nowIso_(), duration_ms: Math.max(0, Number(durationMs || 0)),
    detail: cleanText_(detail, 500), review_status: String(reviewStatus || 'NEW')
  });
}
function cancelAttemptForNewSession_(attempt, participantId, reason, eventType) {
  if (!attempt || attempt.status !== 'IN_PROGRESS') return false;
  var count = 0; try { count = JSON.parse(attempt.question_ids_json || '[]').length; } catch (e) {}
  updateById_('Attempts', 'attempt_id', attempt.attempt_id, {
    status: 'CANCELLED_RELOGIN', answers_json: JSON.stringify(Array(count).fill(null)), answers_revision: 0,
    answers_updated_at: nowIso_(), last_seen_at: nowIso_(),
    suspicious_flags: appendFlag_(attempt.suspicious_flags, 'CANCELLED_BY_SESSION_REPLACEMENT'),
    security_review_status: 'NEW', security_review_note: '', security_reviewed_by: '', security_reviewed_at: ''
  });
  var prediction = readRows_('Predictions').filter(function (x) { return x.participant_id === participantId && Number(x.round_no) === Number(attempt.round_no) && !bool_(x.locked); })[0];
  if (prediction) updateById_('Predictions', 'prediction_id', prediction.prediction_id, { predicted_perfect_count: '', updated_at: nowIso_() });
  writeExamEvent_(participantId, attempt.attempt_id, Number(attempt.round_no), eventType || 'SESSION_REPLACED_LOGIN', 0, reason || 'Luot thi dang lam da bi huy do phien dang nhap moi.', 'NEW');
  return true;
}
function createSession_(role, id, version) { var token = Utilities.getUuid().replace(/-/g, '') + Utilities.getUuid().replace(/-/g, ''); CacheService.getScriptCache().put('SESSION:' + secretHash_(token, 'session'), JSON.stringify({ role: role, id: id, version: version === undefined ? null : Number(version), createdAt: nowIso_() }), APP.SESSION_TTL); return token; }
function getSession_(token) { if (!token) return null; var raw = CacheService.getScriptCache().get('SESSION:' + secretHash_(String(token), 'session')); try { return raw ? JSON.parse(raw) : null; } catch (e) { return null; } }
function removeSession_(token) { if (token) CacheService.getScriptCache().remove('SESSION:' + secretHash_(String(token), 'session')); }
function secretHash_(value, salt) { return Utilities.base64EncodeWebSafe(Utilities.computeHmacSha256Signature(String(value), String(salt))); }
function normalizeName_(v) { return String(v || '').replace(/\s+/g, ' ').trim(); }
function normalizePhone_(v) { return String(v || '').replace(/[\s().-]/g, '').trim(); }
function phoneComparable_(v) { var s = normalizePhone_(v); if (/^0\d{9}$/.test(s)) return '+84' + s.substring(1); if (/^84\d{9}$/.test(s)) return '+' + s; return s; }
function normalizeSearch_(v) { return String(v || '').normalize ? String(v || '').normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase().replace(/đ/g, 'd').replace(/\s+/g, ' ').trim() : String(v || '').toLowerCase().trim(); }
function isIsoDate_(v) { if (!/^\d{4}-\d{2}-\d{2}$/.test(v)) return false; var d = new Date(v + 'T00:00:00Z'); return !isNaN(d.getTime()) && d.toISOString().substring(0, 10) === v; }
function nowIso_() { return Utilities.formatDate(new Date(), APP.TZ, "yyyy-MM-dd'T'HH:mm:ssXXX"); }
function formatDateTimeForMessage_(value) { var d = new Date(value); return isNaN(d.getTime()) ? String(value || '') : Utilities.formatDate(d, APP.TZ, 'dd/MM/yyyy HH:mm'); }
function bool_(v) { return v === true || String(v).toLowerCase() === 'true' || String(v) === '1'; }
function shuffle_(arr) { var a = arr.slice(); for (var i = a.length - 1; i > 0; i--) { var j = Math.floor(Math.random() * (i + 1)); var t = a[i]; a[i] = a[j]; a[j] = t; } return a; }
function publicRound_(r) { var count = getRoundQuestionCount_(r); return { roundNo: Number(r.round_no), title: r.title, description: r.description || '', scheduledAt: r.scheduled_at, endAt: r.end_at || '', durationSeconds: Number(r.duration_seconds), durationMinutes: Math.round(Number(r.duration_seconds) / 60), questionCount: count, maxScore: 100, scorePerCorrect: Math.round((100 / count) * 100) / 100, status: r.status, leaderboardPublished: bool_(r.leaderboard_published), predictionOpen: bool_(r.prediction_open) }; }
function questionForAdmin_(q) { return { questionId: q.question_id, roundNo: Number(q.round_no), isSpare: bool_(q.is_spare), status: q.status, difficulty: q.difficulty, questionText: q.question_text, options: [q.option_a, q.option_b, q.option_c, q.option_d], correctOption: Number(q.correct_option), explanation: q.explanation, source: q.source }; }
function getSheet_(name) {
  var ss = getDb_();
  if (COMPETITION_SCOPED_TABLES_.indexOf(name) >= 0) {
    var id = activeCompetitionId_();
    if (id) {
      var scoped = ss.getSheetByName(competitionSheetName_(id, name));
      if (scoped) return scoped;
      throw new Error('Thiếu bảng dữ liệu riêng ' + name + ' của cuộc thi đang kích hoạt (' + id + '). Hệ thống đã dừng truy cập để tránh trộn dữ liệu giữa các cuộc thi.');
    }
  }
  var sh = ss.getSheetByName(name);
  if (!sh) throw new Error('Thieu bang du lieu: ' + name);
  return sh;
}
function readRows_(name) { var sh = getSheet_(name), values = sh.getDataRange().getValues(); if (values.length < 2) return []; var headers = values[0]; return values.slice(1).filter(function (r) { return r.some(function (v) { return v !== ''; }); }).map(function (r) { var o = {}; headers.forEach(function (h, i) { o[h] = sheetCellValue_(r[i], h); }); return o; }); }
function appendObject_(name, obj) { var sh = getSheet_(name); var width = sh.getLastColumn(); var headers = sh.getRange(1, 1, 1, width).getValues()[0].map(String); sh.appendRow(headers.map(function (h) { return obj[h] === undefined ? '' : obj[h]; })); }
function findById_(name, key, value) { var rows = readRows_(name); for (var i = 0; i < rows.length; i++) if (String(rows[i][key]) === String(value)) return rows[i]; return null; }
function updateById_(name, key, value, patch) { var sh = getSheet_(name), data = sh.getDataRange().getValues(), headers = data[0], keyIndex = headers.indexOf(key); if (keyIndex < 0) throw new Error('Khong tim thay khoa du lieu.'); for (var r = 1; r < data.length; r++) { if (String(data[r][keyIndex]) === String(value)) { Object.keys(patch).forEach(function (k) { var idx = headers.indexOf(k); if (idx >= 0) data[r][idx] = patch[k]; }); sh.getRange(r + 1, 1, 1, headers.length).setValues([data[r]]); return true; } } throw new Error('Khong tim thay ban ghi de cap nhat.'); }
function setSetting_(key, value) { var rows = readRows_('Settings'), existing = rows.filter(function (r) { return r.key === key; })[0]; if (existing) updateById_('Settings', 'key', key, { value: String(value), updated_at: nowIso_() }); else appendObject_('Settings', { key: key, value: String(value), updated_at: nowIso_() }); }
function getSetting_(key) { var rows = readRows_('Settings'), r = rows.filter(function (x) { return x.key === key; })[0]; return r ? String(r.value) : ''; }
function audit_(actor, action, entityType, entityId, detail) { try { appendObject_('AuditLogs', { log_id: 'LOG-' + Utilities.getUuid().replace(/-/g, '').substring(0, 12), timestamp: nowIso_(), actor: String(actor), action: String(action), entity_type: String(entityType), entity_id: String(entityId), detail: String(detail || '').substring(0, 1000) }); } catch (e) { console.error('Audit failed: ' + e.message); } }
