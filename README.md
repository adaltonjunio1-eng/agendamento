<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BRUNO FERREIRA - Barbearia Premium</title>
    <style>
        :root {
            --primary: #0A0F1C;
            --secondary: #C8A951;
            --accent: #8B0000;
            --surface: #1A1F2C;
            --surface-light: #2A2F3C;
            --text-primary: #FFFFFF;
            --text-secondary: #B0B0B0;
            --gold-light: #E5D7A3;
            --success: #27AE60;
            --warning: #F39C12;
            --danger: #E74C3C;
            --info: #3498DB;
            --shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
            --radius: 16px;
            --transition: all 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            
            --ciano: #00F5D4;
            --roxo: #9D4EDD;
            --laranja: #FF6D00;
            --gradiente-logo: linear-gradient(135deg, var(--ciano), var(--roxo), var(--laranja));
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
        }

        body {
            background: var(--primary);
            color: var(--text-primary);
            line-height: 1.6;
            overflow-x: hidden;
        }

        .app-container {
            max-width: 400px;
            margin: 0 auto;
            min-height: 100vh;
            background: var(--surface);
            position: relative;
            box-shadow: var(--shadow);
        }

        /* Header */
        .header {
            background: linear-gradient(rgba(10, 15, 28, 0.9), rgba(10, 15, 28, 0.7)), url('https://images.unsplash.com/photo-1585747860715-2ba37e788b70?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2074&q=80');
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            padding: 25px 20px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .header::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(45deg, rgba(200, 169, 81, 0.1), transparent);
        }

        .logo-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 8px;
        }

        .logo-moderna {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 8px;
            padding: 15px;
        }

        .logo-simbolo {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            margin-bottom: 8px;
        }

        .particula {
            width: 24px;
            height: 24px;
            border-radius: 50%;
            background: var(--gradiente-logo);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-weight: 800;
            font-size: 12px;
            box-shadow: 0 4px 15px rgba(157, 78, 221, 0.3);
            animation: pulse 2s infinite;
        }

        .particula:nth-child(1) { animation-delay: 0s; }
        .particula:nth-child(2) { animation-delay: 0.2s; }
        .particula:nth-child(3) { animation-delay: 0.4s; }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        .logo-texto {
            font-size: 24px;
            font-weight: 800;
            background: var(--gradiente-logo);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            letter-spacing: 1px;
            text-align: center;
            line-height: 1.1;
        }

        .logo-subtitle {
            font-size: 12px;
            color: var(--gold-light);
            letter-spacing: 3px;
            font-weight: 300;
            margin-top: 5px;
            text-transform: uppercase;
        }

        /* Botão Admin */
        .admin-access-btn {
            position: absolute;
            top: 20px;
            right: 20px;
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(200, 169, 81, 0.3);
            border-radius: 50%;
            padding: 12px;
            color: var(--text-secondary);
            cursor: pointer;
            transition: var(--transition);
            font-size: 16px;
            width: 44px;
            height: 44px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .admin-access-btn:hover {
            background: rgba(200, 169, 81, 0.1);
            color: var(--secondary);
            border-color: var(--secondary);
            transform: scale(1.1);
        }

        /* Navigation */
        .nav-tabs {
            display: flex;
            background: var(--primary);
            border-bottom: 1px solid rgba(200, 169, 81, 0.2);
            position: sticky;
            top: 0;
            z-index: 100;
            backdrop-filter: blur(10px);
            overflow-x: auto;
        }

        .nav-tab {
            flex: 1;
            padding: 18px 8px;
            text-align: center;
            background: none;
            border: none;
            color: var(--text-secondary);
            font-weight: 600;
            font-size: 12px;
            cursor: pointer;
            transition: var(--transition);
            border-bottom: 3px solid transparent;
            min-width: 80px;
        }

        .nav-tab.active {
            color: var(--secondary);
            border-bottom-color: var(--secondary);
        }

        .nav-tab i {
            display: block;
            font-size: 16px;
            margin-bottom: 6px;
        }

        .content-section {
            display: none;
            animation: fadeInUp 0.5s ease;
        }

        .content-section.active {
            display: block;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .section-hero {
            background-size: cover;
            background-position: center;
            background-blend-mode: overlay;
            background-repeat: no-repeat;
            padding: 30px 20px;
            position: relative;
            min-height: calc(100vh - 140px);
        }

        .section-hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(135deg, rgba(10, 15, 28, 0.9), rgba(26, 31, 44, 0.8));
        }

        .section-content {
            position: relative;
            z-index: 2;
        }

        .phone-login-section {
            background: linear-gradient(rgba(10, 15, 28, 0.95), rgba(10, 15, 28, 0.9)), url('https://images.unsplash.com/photo-1562157873-818bc0726f68?ixlib=rb-4.0.3&auto=format&fit=crop&w=2074&q=80');
        }

        .services-section {
            background: linear-gradient(rgba(10, 15, 28, 0.95), rgba(10, 15, 28, 0.9)), url('https://images.unsplash.com/photo-1599351431208-50ef6f1e5e2a?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
        }

        .booking-section {
            background: linear-gradient(rgba(10, 15, 28, 0.95), rgba(10, 15, 28, 0.9)), url('https://images.unsplash.com/photo-1511735111819-9a3f7709049c?ixlib=rb-4.0.3&auto=format&fit=crop&w=1974&q=80');
        }

        .confirmation-section {
            background: linear-gradient(rgba(10, 15, 28, 0.95), rgba(10, 15, 28, 0.9)), url('https://images.unsplash.com/photo-1544140708-514b7837e6b5?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
            text-align: center;
        }

        .consultation-section {
            background: linear-gradient(rgba(10, 15, 28, 0.95), rgba(10, 15, 28, 0.9)), url('https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
        }

        .admin-login-section, .admin-section, .admin-images-section, .admin-schedule-section {
            background: linear-gradient(rgba(10, 15, 28, 0.95), rgba(10, 15, 28, 0.9)), url('https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
        }

        /* Forms */
        .phone-form, .admin-login-form, .consultation-form {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(200, 169, 81, 0.2);
            border-radius: var(--radius);
            padding: 30px;
            margin: 30px 0;
        }

        .form-group {
            margin-bottom: 25px;
        }

        .form-label {
            display: block;
            margin-bottom: 10px;
            color: var(--text-secondary);
            font-weight: 600;
        }

        .phone-input-container, .admin-input-container {
            display: flex;
            align-items: center;
            background: rgba(255, 255, 255, 0.08);
            border: 2px solid rgba(200, 169, 81, 0.3);
            border-radius: var(--radius);
            overflow: hidden;
            transition: var(--transition);
        }

        .phone-input-container:focus-within, .admin-input-container:focus-within {
            border-color: var(--secondary);
            box-shadow: 0 0 0 3px rgba(200, 169, 81, 0.1);
        }

        .country-code, .admin-input-icon {
            padding: 16px 12px;
            background: rgba(200, 169, 81, 0.1);
            color: var(--secondary);
            font-weight: 600;
            border-right: 1px solid rgba(200, 169, 81, 0.3);
        }

        .admin-input-icon {
            min-width: 50px;
            text-align: center;
        }

        .phone-input, .admin-input {
            flex: 1;
            padding: 16px;
            background: transparent;
            border: none;
            color: var(--text-primary);
            font-size: 16px;
            outline: none;
        }

        .phone-input::placeholder, .admin-input::placeholder {
            color: var(--text-secondary);
        }

        .terms-text {
            text-align: center;
            color: var(--text-secondary);
            font-size: 14px;
            margin: 20px 0;
        }

        .terms-text a {
            color: var(--secondary);
            text-decoration: none;
        }

        /* Services */
        .service-list {
            display: flex;
            flex-direction: column;
            gap: 16px;
            margin: 20px 0;
        }

        .service-item {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(200, 169, 81, 0.2);
            border-radius: var(--radius);
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: var(--transition);
            cursor: pointer;
            position: relative;
        }

        .service-item:hover {
            border-color: var(--secondary);
            transform: translateY(-2px);
        }

        .service-item.selected {
            border-color: var(--secondary);
            background: rgba(200, 169, 81, 0.1);
        }

        .service-info h3 {
            color: var(--secondary);
            margin-bottom: 6px;
            font-size: 16px;
            font-weight: 700;
        }

        .service-description {
            color: var(--text-secondary);
            font-size: 13px;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .service-price {
            font-size: 18px;
            font-weight: 800;
            color: var(--secondary);
            text-align: right;
        }

        .service-duration {
            font-size: 12px;
            color: var(--gold-light);
            margin-top: 4px;
        }

        .featured-badge {
            position: absolute;
            top: -10px;
            right: 20px;
            background: var(--gradiente-logo);
            color: var(--primary);
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 10px;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .service-icon {
            width: 40px;
            height: 40px;
            background: rgba(200, 169, 81, 0.1);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 15px;
            color: var(--secondary);
            font-size: 18px;
        }

        .service-header {
            display: flex;
            align-items: center;
        }

        /* Booking */
        .booking-summary {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(200, 169, 81, 0.2);
            border-radius: var(--radius);
            padding: 25px;
            margin: 20px 0;
        }

        .summary-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 12px;
            padding-bottom: 12px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .summary-item:last-child {
            border-bottom: none;
            margin-bottom: 0;
            padding-bottom: 0;
        }

        .summary-total {
            font-weight: 800;
            color: var(--secondary);
            font-size: 18px;
        }

        /* Date Selection */
        .date-selection {
            margin: 20px 0;
        }

        .week-navigation {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }

        .week-nav-btn {
            background: rgba(200, 169, 81, 0.1);
            border: 1px solid rgba(200, 169, 81, 0.3);
            color: var(--secondary);
            border-radius: var(--radius);
            padding: 8px 12px;
            cursor: pointer;
            transition: var(--transition);
            font-size: 14px;
        }

        .week-nav-btn:hover {
            background: rgba(200, 169, 81, 0.2);
        }

        .week-display {
            font-weight: 600;
            color: var(--secondary);
            text-align: center;
        }

        .days-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 8px;
            margin-bottom: 15px;
        }

        .day-header {
            text-align: center;
            font-size: 11px;
            color: var(--text-secondary);
            padding: 8px 4px;
            text-transform: uppercase;
            font-weight: 600;
        }

        .day-cell {
            aspect-ratio: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            background: rgba(255, 255, 255, 0.05);
            border: 2px solid transparent;
            border-radius: 10px;
            cursor: pointer;
            transition: var(--transition);
            padding: 8px 4px;
        }

        .day-cell:hover {
            border-color: rgba(200, 169, 81, 0.3);
        }

        .day-cell.selected {
            background: rgba(200, 169, 81, 0.1);
            border-color: var(--secondary);
        }

        .day-cell.unavailable {
            background: rgba(231, 76, 60, 0.1);
            color: var(--text-secondary);
            cursor: not-allowed;
            opacity: 0.5;
        }

        .day-cell.today {
            background: rgba(52, 152, 219, 0.1);
            border-color: var(--info);
        }

        .day-number {
            font-size: 16px;
            font-weight: 700;
            margin-bottom: 2px;
        }

        .day-name {
            font-size: 9px;
            color: var(--text-secondary);
            text-transform: uppercase;
        }

        .month-year {
            text-align: center;
            color: var(--secondary);
            font-weight: 600;
            margin-bottom: 15px;
            font-size: 16px;
        }

        .time-selection {
            margin-top: 20px;
        }

        .time-slots {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            margin: 20px 0;
        }

        .time-slot {
            padding: 14px 8px;
            background: rgba(255, 255, 255, 0.05);
            border: 2px solid transparent;
            border-radius: 10px;
            text-align: center;
            cursor: pointer;
            transition: var(--transition);
            font-weight: 600;
        }

        .time-slot:hover {
            border-color: var(--secondary);
        }

        .time-slot.selected {
            background: var(--secondary);
            color: var(--primary);
            border-color: var(--secondary);
        }

        .time-slot.unavailable {
            background: rgba(231, 76, 60, 0.1);
            color: var(--text-secondary);
            cursor: not-allowed;
            opacity: 0.5;
        }

        .no-slots-message {
            text-align: center;
            color: var(--text-secondary);
            padding: 20px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: var(--radius);
            margin: 15px 0;
        }

        /* Confirmation */
        .confirmation-icon {
            width: 80px;
            height: 80px;
            background: var(--success);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 25px;
            font-size: 32px;
            color: white;
        }

        .confirmation-details {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(200, 169, 81, 0.2);
            border-radius: var(--radius);
            padding: 25px;
            margin: 25px 0;
            text-align: left;
        }

        .detail-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 12px;
            padding-bottom: 12px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .detail-item:last-child {
            border-bottom: none;
            margin-bottom: 0;
            padding-bottom: 0;
        }

        /* Consultation Results */
        .consultation-results {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(200, 169, 81, 0.2);
            border-radius: var(--radius);
            padding: 25px;
            margin: 25px 0;
        }

        .booking-card {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(200, 169, 81, 0.2);
            border-radius: var(--radius);
            padding: 20px;
            margin-bottom: 15px;
            transition: var(--transition);
        }

        .booking-card:hover {
            border-color: var(--secondary);
            transform: translateY(-2px);
        }

        .booking-card:last-child {
            margin-bottom: 0;
        }

        .booking-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
        }

        .booking-service {
            color: var(--secondary);
            font-weight: 700;
            font-size: 16px;
        }

        .booking-date {
            color: var(--text-secondary);
            font-size: 14px;
        }

        .booking-details {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-top: 10px;
        }

        .booking-detail {
            display: flex;
            flex-direction: column;
        }

        .detail-label {
            font-size: 12px;
            color: var(--text-secondary);
            margin-bottom: 4px;
        }

        .detail-value {
            font-size: 14px;
            font-weight: 600;
        }

        .no-bookings {
            text-align: center;
            padding: 40px 20px;
            color: var(--text-secondary);
        }

        .no-bookings i {
            font-size: 48px;
            margin-bottom: 15px;
            color: var(--text-secondary);
        }

        /* Admin Sections */
        .admin-settings, .loyalty-section, .service-management, .recent-bookings, .schedule-management {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(200, 169, 81, 0.2);
            border-radius: var(--radius);
            padding: 20px;
            margin: 20px 0;
        }

        .settings-group {
            margin-bottom: 20px;
        }

        .settings-group:last-child {
            margin-bottom: 0;
        }

        .settings-label {
            display: block;
            margin-bottom: 8px;
            color: var(--secondary);
            font-weight: 600;
            font-size: 14px;
        }

        .settings-input {
            width: 100%;
            padding: 12px;
            background: rgba(255, 255, 255, 0.08);
            border: 2px solid rgba(200, 169, 81, 0.3);
            border-radius: var(--radius);
            color: var(--text-primary);
            font-size: 14px;
            transition: var(--transition);
        }

        .settings-input:focus {
            border-color: var(--secondary);
            outline: none;
        }

        .settings-textarea {
            min-height: 100px;
            resize: vertical;
        }

        .settings-help {
            font-size: 12px;
            color: var(--text-secondary);
            margin-top: 5px;
        }

        .test-notification-btn, .send-all-btn {
            width: 100%;
            padding: 12px;
            border-radius: var(--radius);
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            margin-top: 10px;
            border: 2px solid;
        }

        .test-notification-btn {
            background: rgba(39, 174, 96, 0.1);
            border-color: var(--success);
            color: var(--success);
        }

        .test-notification-btn:hover {
            background: var(--success);
            color: white;
        }

        .send-all-btn {
            background: rgba(52, 152, 219, 0.1);
            border-color: var(--info);
            color: var(--info);
        }

        .send-all-btn:hover {
            background: var(--info);
            color: white;
        }

        /* Stats */
        .admin-stats, .loyalty-stats {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            margin: 20px 0;
        }

        .stat-card, .loyalty-stat {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(200, 169, 81, 0.2);
            border-radius: var(--radius);
            padding: 20px;
            text-align: center;
            transition: var(--transition);
        }

        .stat-card:hover, .loyalty-stat:hover {
            border-color: var(--secondary);
            transform: translateY(-2px);
        }

        .stat-value, .loyalty-value {
            font-size: 24px;
            font-weight: 800;
            color: var(--secondary);
            margin-bottom: 5px;
        }

        .loyalty-value {
            color: var(--info);
            font-size: 20px;
        }

        .stat-label, .loyalty-label {
            font-size: 12px;
            color: var(--text-secondary);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .loyalty-label {
            font-size: 11px;
        }

        /* Chart */
        .chart-container {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(200, 169, 81, 0.2);
            border-radius: var(--radius);
            padding: 20px;
            margin: 20px 0;
            height: 250px;
            position: relative;
        }

        .chart {
            width: 100%;
            height: 100%;
            display: flex;
            align-items: end;
            justify-content: space-between;
            gap: 10px;
        }

        .chart-bar {
            flex: 1;
            background: var(--gradiente-logo);
            border-radius: 8px 8px 0 0;
            position: relative;
            transition: var(--transition);
            min-height: 10px;
        }

        .chart-bar:hover {
            opacity: 0.8;
            transform: scaleY(1.05);
        }

        .chart-label {
            position: absolute;
            bottom: -25px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 10px;
            color: var(--text-secondary);
            white-space: nowrap;
        }

        .chart-value {
            position: absolute;
            top: -25px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 10px;
            color: var(--secondary);
            font-weight: 600;
        }

        /* Lists */
        .client-list, .recent-bookings {
            max-height: 300px;
            overflow-y: auto;
            margin-top: 15px;
        }

        .client-item, .booking-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .client-item:last-child, .booking-item:last-child {
            border-bottom: none;
        }

        .client-info h4, .booking-info h4 {
            color: var(--secondary);
            font-size: 14px;
            margin-bottom: 4px;
        }

        .client-meta, .booking-meta {
            font-size: 11px;
            color: var(--text-secondary);
        }

        .booking-amount {
            font-weight: 700;
            color: var(--secondary);
        }

        .client-actions, .service-actions {
            display: flex;
            gap: 8px;
        }

        .btn-small {
            padding: 6px 10px;
            font-size: 11px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            transition: var(--transition);
        }

        .btn-message {
            background: var(--info);
            color: white;
        }

        .btn-remove, .btn-delete {
            background: var(--danger);
            color: white;
        }

        .btn-edit {
            background: var(--warning);
            color: var(--primary);
        }

        .status-badge {
            padding: 4px 8px;
            border-radius: 12px;
            font-size: 10px;
            font-weight: 600;
            text-transform: uppercase;
        }

        .status-completed {
            background: var(--success);
            color: white;
        }

        .status-pending {
            background: var(--warning);
            color: var(--primary);
        }

        .status-cancelled {
            background: var(--danger);
            color: white;
        }

        .status-confirmed {
            background: var(--info);
            color: white;
        }

        /* Admin Actions */
        .admin-actions {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin: 20px 0;
        }

        .admin-btn {
            padding: 12px;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(200, 169, 81, 0.3);
            border-radius: var(--radius);
            color: var(--text-primary);
            font-size: 12px;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 5px;
        }

        .admin-btn:hover {
            background: rgba(200, 169, 81, 0.1);
            border-color: var(--secondary);
        }

        .admin-btn i {
            font-size: 16px;
            color: var(--secondary);
        }

        .logout-btn {
            background: rgba(231, 76, 60, 0.1);
            border-color: rgba(231, 76, 60, 0.3);
            color: var(--danger);
        }

        .logout-btn:hover {
            background: rgba(231, 76, 60, 0.2);
            border-color: var(--danger);
        }

        /* Service Management */
        .service-form {
            display: grid;
            gap: 15px;
            margin-bottom: 20px;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }

        /* Schedule Management */
        .schedule-days-container {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin-top: 20px;
        }

        .schedule-day-card {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(200, 169, 81, 0.3);
            border-radius: var(--radius);
            padding: 20px;
            transition: var(--transition);
        }

        .schedule-day-card:hover {
            border-color: var(--secondary);
            transform: translateY(-2px);
        }

        .schedule-day-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .schedule-day-title {
            display: flex;
            align-items: center;
            gap: 10px;
            color: var(--secondary);
            font-weight: 700;
            font-size: 16px;
        }

        .schedule-day-status {
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
            text-transform: uppercase;
        }

        .status-open {
            background: rgba(39, 174, 96, 0.2);
            color: var(--success);
        }

        .status-closed {
            background: rgba(231, 76, 60, 0.2);
            color: var(--danger);
        }

        .schedule-time-controls {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-bottom: 15px;
        }

        .time-control-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .time-control-label {
            font-size: 12px;
            color: var(--text-secondary);
            font-weight: 600;
        }

        .time-control-input {
            padding: 12px;
            background: rgba(255, 255, 255, 0.08);
            border: 2px solid rgba(200, 169, 81, 0.3);
            border-radius: var(--radius);
            color: var(--text-primary);
            font-size: 14px;
            transition: var(--transition);
        }

        .time-control-input:focus {
            border-color: var(--secondary);
            outline: none;
        }

        .time-control-input:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .schedule-actions {
            display: flex;
            gap: 10px;
            margin-top: 15px;
        }

        .btn-schedule {
            flex: 1;
            padding: 10px 15px;
            border: none;
            border-radius: var(--radius);
            cursor: pointer;
            transition: var(--transition);
            font-weight: 600;
            font-size: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 5px;
        }

        .btn-save-schedule {
            background: var(--success);
            color: white;
        }

        .btn-save-schedule:hover {
            background: #219653;
        }

        .btn-toggle-schedule {
            background: var(--warning);
            color: var(--primary);
        }

        .btn-toggle-schedule:hover {
            background: #e67e22;
        }

        .schedule-preview {
            margin-top: 15px;
            padding: 15px;
            background: rgba(255, 255, 255, 0.03);
            border-radius: var(--radius);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .preview-title {
            font-size: 12px;
            color: var(--text-secondary);
            margin-bottom: 10px;
            font-weight: 600;
        }

        .preview-slots-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .preview-slot {
            padding: 6px 10px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 6px;
            font-size: 11px;
            color: var(--text-secondary);
            display: flex;
            align-items: center;
            gap: 4px;
        }

        .preview-slot.removed {
            background: rgba(231, 76, 60, 0.2);
            color: var(--danger);
            text-decoration: line-through;
        }

        .preview-slot.added {
            background: rgba(39, 174, 96, 0.2);
            color: var(--success);
        }

        .slot-actions {
            display: flex;
            gap: 4px;
        }

        .btn-slot {
            padding: 2px 4px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 9px;
            transition: var(--transition);
        }

        .btn-remove-slot {
            background: var(--danger);
            color: white;
        }

        .btn-add-slot {
            background: var(--success);
            color: white;
        }

        .custom-time-section {
            margin-top: 15px;
            padding-top: 15px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }

        .custom-time-controls {
            display: flex;
            gap: 10px;
            margin-top: 10px;
        }

        .custom-time-input {
            flex: 1;
            padding: 10px;
            background: rgba(255, 255, 255, 0.08);
            border: 2px solid rgba(200, 169, 81, 0.3);
            border-radius: var(--radius);
            color: var(--text-primary);
            font-size: 12px;
        }

        .btn-add-custom {
            padding: 10px 15px;
            background: var(--info);
            color: white;
            border: none;
            border-radius: var(--radius);
            cursor: pointer;
            transition: var(--transition);
            font-weight: 600;
            font-size: 12px;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .btn-add-custom:hover {
            background: #2980b9;
        }

        .btn-add-custom:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        /* Buttons */
        .btn-primary {
            width: 100%;
            padding: 18px;
            background: linear-gradient(135deg, var(--secondary), #D4B85E);
            color: var(--primary);
            border: none;
            border-radius: var(--radius);
            font-weight: 700;
            font-size: 16px;
            cursor: pointer;
            transition: var(--transition);
            margin-top: 20px;
            position: relative;
            overflow: hidden;
        }

        .btn-primary:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }

        .btn-primary:not(:disabled):hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 25px rgba(200, 169, 81, 0.3);
        }

        .btn-secondary {
            width: 100%;
            padding: 16px;
            background: transparent;
            border: 2px solid var(--secondary);
            color: var(--secondary);
            border-radius: var(--radius);
            font-weight: 600;
            font-size: 16px;
            cursor: pointer;
            transition: var(--transition);
            margin-top: 15px;
        }

        .btn-secondary:hover {
            background: rgba(200, 169, 81, 0.1);
        }

        /* Titles */
        .section-title {
            font-size: 24px;
            font-weight: 700;
            margin-bottom: 25px;
            color: var(--secondary);
            text-align: center;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .barber-info {
            text-align: center;
            margin-bottom: 25px;
            padding: 20px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: var(--radius);
        }

        .barber-name {
            font-size: 20px;
            font-weight: 700;
            color: var(--secondary);
            margin-bottom: 8px;
        }

        .barber-specialty {
            color: var(--text-secondary);
            font-size: 14px;
        }

        /* Notification */
        .notification {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: var(--success);
            color: white;
            padding: 15px 25px;
            border-radius: var(--radius);
            font-weight: 600;
            z-index: 1000;
            animation: slideDown 0.3s ease;
            box-shadow: var(--shadow);
        }

        .notification.error {
            background: var(--danger);
        }

        .notification.warning {
            background: var(--warning);
        }

        .notification.info {
            background: var(--info);
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateX(-50%) translateY(-20px);
            }
            to {
                opacity: 1;
                transform: translateX(-50%) translateY(0);
            }
        }

        /* Image Management */
        .image-management {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(200, 169, 81, 0.2);
            border-radius: var(--radius);
            padding: 20px;
            margin: 20px 0;
        }

        .image-section {
            margin-bottom: 25px;
            padding-bottom: 25px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .image-section:last-child {
            border-bottom: none;
            margin-bottom: 0;
        }

        .image-preview {
            width: 100%;
            height: 120px;
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            border-radius: var(--radius);
            margin: 10px 0;
            border: 2px solid rgba(200, 169, 81, 0.3);
            transition: var(--transition);
        }

        .image-preview:hover {
            border-color: var(--secondary);
            transform: scale(1.02);
        }

        .image-actions {
            display: flex;
            gap: 8px;
            margin-top: 10px;
        }

        .image-url-input {
            width: 100%;
            padding: 10px;
            background: rgba(255, 255, 255, 0.08);
            border: 2px solid rgba(200, 169, 81, 0.3);
            border-radius: var(--radius);
            color: var(--text-primary);
            font-size: 12px;
            margin-bottom: 10px;
        }

        .image-url-input:focus {
            border-color: var(--secondary);
            outline: none;
        }

        .btn-image {
            flex: 1;
            padding: 8px 12px;
            border: none;
            border-radius: var(--radius);
            cursor: pointer;
            transition: var(--transition);
            font-weight: 600;
            font-size: 11px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 4px;
        }

        .btn-upload {
            background: var(--info);
            color: white;
        }

        .btn-upload:hover {
            background: #2980b9;
        }

        .btn-reset {
            background: var(--warning);
            color: var(--primary);
        }

        .btn-reset:hover {
            background: #e67e22;
        }

        .btn-test {
            background: var(--success);
            color: white;
        }

        .btn-test:hover {
            background: #219653;
        }

        .image-section-title {
            color: var(--secondary);
            font-size: 14px;
            font-weight: 700;
            margin-bottom: 8px;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .image-description {
            font-size: 11px;
            color: var(--text-secondary);
            margin-bottom: 8px;
        }

        .file-input-wrapper {
            position: relative;
            overflow: hidden;
            display: inline-block;
            width: 100%;
            margin-bottom: 8px;
        }

        .file-input-wrapper input[type=file] {
            position: absolute;
            left: 0;
            top: 0;
            opacity: 0;
            width: 100%;
            height: 100%;
            cursor: pointer;
        }

        .upload-area {
            border: 2px dashed rgba(200, 169, 81, 0.3);
            border-radius: var(--radius);
            padding: 15px;
            text-align: center;
            transition: var(--transition);
            cursor: pointer;
        }

        .upload-area:hover {
            border-color: var(--secondary);
            background: rgba(200, 169, 81, 0.05);
        }

        .upload-area i {
            font-size: 20px;
            color: var(--secondary);
            margin-bottom: 5px;
        }

        .upload-text {
            font-size: 11px;
            color: var(--text-secondary);
        }

        .current-image-info {
            background: rgba(255, 255, 255, 0.05);
            padding: 8px;
            border-radius: var(--radius);
            margin-top: 8px;
            font-size: 10px;
            color: var(--text-secondary);
            word-break: break-all;
        }

        .batch-actions {
            display: flex;
            gap: 10px;
            margin-top: 15px;
        }

        .btn-batch {
            flex: 1;
            padding: 10px;
            border: none;
            border-radius: var(--radius);
            cursor: pointer;
            transition: var(--transition);
            font-weight: 600;
            font-size: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 5px;
        }

        .btn-batch-test {
            background: var(--success);
            color: white;
        }

        .btn-batch-reset {
            background: var(--warning);
            color: var(--primary);
        }

        /* Botão de Gerenciamento de Imagens */
        .images-btn {
            background: rgba(157, 78, 221, 0.1);
            border-color: rgba(157, 78, 221, 0.3);
            color: var(--roxo);
        }

        .images-btn:hover {
            background: rgba(157, 78, 221, 0.2);
            border-color: var(--roxo);
        }

        /* Botão de Gerenciamento de Horários */
        .schedule-btn {
            background: rgba(52, 152, 219, 0.1);
            border-color: rgba(52, 152, 219, 0.3);
            color: var(--info);
        }

        .schedule-btn:hover {
            background: rgba(52, 152, 219, 0.2);
            border-color: var(--info);
        }

        /* Botão de Consulta */
        .consultation-btn {
            background: rgba(39, 174, 96, 0.1);
            border-color: rgba(39, 174, 96, 0.3);
            color: var(--success);
        }

        .consultation-btn:hover {
            background: rgba(39, 174, 96, 0.2);
            border-color: var(--success);
        }

        /* Responsive */
        @media (max-width: 480px) {
            .app-container {
                max-width: 100%;
            }
            
            .nav-tab {
                padding: 16px 4px;
                font-size: 11px;
            }
            
            .time-slots {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .logo-texto {
                font-size: 20px;
            }
            
            .particula {
                width: 20px;
                height: 20px;
                font-size: 10px;
            }
            
            .admin-stats, .loyalty-stats {
                grid-template-columns: 1fr;
            }
            
            .admin-actions {
                grid-template-columns: 1fr;
            }
            
            .form-row {
                grid-template-columns: 1fr;
            }
            
            .admin-access-btn {
                width: 40px;
                height: 40px;
                padding: 10px;
            }
            
            .image-actions, .batch-actions, .day-actions {
                flex-direction: column;
            }
            
            .btn-image, .btn-batch, .btn-day {
                width: 100%;
            }
            
            .time-inputs {
                grid-template-columns: 1fr;
            }
            
            .custom-time-input {
                flex-direction: column;
            }
            
            .booking-details {
                grid-template-columns: 1fr;
            }
            
            .days-grid {
                gap: 4px;
            }
            
            .day-cell {
                padding: 6px 2px;
            }
            
            .day-number {
                font-size: 14px;
            }
            
            .day-name {
                font-size: 8px;
            }
            
            .week-nav-btn {
                padding: 6px 8px;
                font-size: 12px;
            }
            
            .schedule-time-controls {
                grid-template-columns: 1fr;
            }
            
            .schedule-actions {
                flex-direction: column;
            }
            
            .custom-time-controls {
                flex-direction: column;
            }
            
            .preview-slots-grid {
                justify-content: center;
            }
        }
    </style>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
</head>
<body>
    <div class="app-container">
        <!-- Header -->
        <div class="header" id="headerSection">
            <div class="logo-container">
                <div class="logo-moderna">
                    <div class="logo-simbolo">
                        <div class="particula">⦿</div>
                        <div class="particula">∘</div>
                        <div class="particula">°</div>
                    </div>
                    <div class="logo-texto">BRUNO FERREIRA</div>
                    <div class="logo-subtitle">BARBEARIA PREMIUM</div>
                </div>
            </div>
            
            <button class="admin-access-btn" id="adminAccessBtn" onclick="showAdminLogin()" title="Acesso Administrativo">
                <i class="fas fa-lock"></i>
            </button>
        </div>

        <!-- Navigation -->
        <div class="nav-tabs">
            <button class="nav-tab active" data-tab="login">
                <i class="fas fa-mobile-alt"></i>
                Celular
            </button>
            <button class="nav-tab" data-tab="consultar">
                <i class="fas fa-search"></i>
                Consultar
            </button>
            <button class="nav-tab" data-tab="servicos">
                <i class="fas fa-scissors"></i>
                Serviços
            </button>
            <button class="nav-tab" data-tab="agendar">
                <i class="fas fa-calendar-alt"></i>
                Agendar
            </button>
            <button class="nav-tab" data-tab="confirmacao">
                <i class="fas fa-check-circle"></i>
                Confirmação
            </button>
        </div>

        <!-- Phone Login Section -->
        <div class="content-section active" id="login">
            <div class="section-hero phone-login-section" id="phoneLoginSection">
                <div class="section-content">
                    <div class="barber-info">
                        <div class="barber-name">Bruno Ferreira</div>
                        <div class="barber-specialty">Especialista em Cortes Masculinos</div>
                    </div>

                    <h2 class="section-title">Agendamento por Celular</h2>
                    <div class="phone-form">
                        <div class="form-group">
                            <label class="form-label">Número do Celular</label>
                            <div class="phone-input-container">
                                <div class="country-code">+55</div>
                                <input type="tel" class="phone-input" placeholder="(11) 99999-9999" id="phoneNumber">
                            </div>
                        </div>
                        
                        <div class="form-group">
                            <label class="form-label">Seu Nome</label>
                            <div class="phone-input-container">
                                <input type="text" class="phone-input" placeholder="Digite seu nome completo" id="userName">
                            </div>
                        </div>

                        <div class="terms-text">
                            Ao continuar, você concorda com nossos <a href="#">Termos de Uso</a> e <a href="#">Política de Privacidade</a>
                        </div>

                        <button class="btn-primary" onclick="verifyPhone()">
                            <i class="fas fa-sms"></i>
                            Enviar Código de Verificação
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Consultation Section -->
        <div class="content-section" id="consultar">
            <div class="section-hero consultation-section" id="consultationSection">
                <div class="section-content">
                    <div class="barber-info">
                        <div class="barber-name">Bruno Ferreira</div>
                        <div class="barber-specialty">Consulte seus agendamentos</div>
                    </div>

                    <h2 class="section-title">Consultar Agendamentos</h2>
                    <div class="consultation-form">
                        <div class="form-group">
                            <label class="form-label">Número do Celular</label>
                            <div class="phone-input-container">
                                <div class="country-code">+55</div>
                                <input type="tel" class="phone-input" placeholder="(11) 99999-9999" id="consultPhoneNumber">
                            </div>
                        </div>
                        
                        <div class="form-group">
                            <label class="form-label">Seu Nome</label>
                            <div class="phone-input-container">
                                <input type="text" class="phone-input" placeholder="Digite seu nome completo" id="consultUserName">
                            </div>
                        </div>

                        <div class="terms-text">
                            Digite o mesmo número e nome usados no agendamento
                        </div>

                        <button class="btn-primary" onclick="consultBookings()">
                            <i class="fas fa-search"></i>
                            Consultar Meus Agendamentos
                        </button>
                    </div>

                    <div class="consultation-results" id="consultationResults" style="display: none;">
                        <h4 style="color: var(--secondary); margin-bottom: 15px; text-align: center;">
                            Seus Agendamentos
                        </h4>
                        <div id="bookingsList">
                            <!-- Agendamentos carregados via JavaScript -->
                        </div>
                    </div>

                    <button class="btn-secondary" onclick="switchTab('login')">
                        <i class="fas fa-arrow-left"></i>
                        Voltar ao Agendamento
                    </button>
                </div>
            </div>
        </div>

        <!-- Services Section -->
        <div class="content-section" id="servicos">
            <div class="section-hero services-section" id="servicesSection">
                <div class="section-content">
                    <div class="barber-info">
                        <div class="barber-name">Bruno Ferreira</div>
                        <div class="barber-specialty">5+ anos de experiência • Especialista em Cortes Masculinos</div>
                    </div>

                    <h2 class="section-title">Serviços Disponíveis</h2>
                    <div class="service-list" id="serviceList">
                        <!-- Serviços carregados via JavaScript -->
                    </div>
                    
                    <button class="btn-primary" onclick="proceedToBooking()" id="continueBtn" disabled>
                        <i class="fas fa-arrow-right"></i>
                        Continuar para Agendamento
                    </button>
                </div>
            </div>
        </div>

        <!-- Booking Section -->
        <div class="content-section" id="agendar">
            <div class="section-hero booking-section" id="bookingSection">
                <div class="section-content">
                    <div class="barber-info">
                        <div class="barber-name">Bruno Ferreira</div>
                        <div class="barber-specialty">Seu especialista</div>
                    </div>

                    <h2 class="section-title">Finalizar Agendamento</h2>
                    
                    <div class="booking-summary">
                        <h4 style="color: var(--secondary); margin-bottom: 15px;">Resumo do Pedido</h4>
                        <div class="summary-item">
                            <span>Serviço:</span>
                            <span id="summary-service">-</span>
                        </div>
                        <div class="summary-item">
                            <span>Duração:</span>
                            <span id="summary-duration">-</span>
                        </div>
                        <div class="summary-item">
                            <span>Valor:</span>
                            <span id="summary-price">-</span>
                        </div>
                        <div class="summary-item summary-total">
                            <span>Total:</span>
                            <span id="summary-total">-</span>
                        </div>
                    </div>

                    <!-- Nova seção de seleção de data -->
                    <div class="date-selection">
                        <h4 style="color: var(--secondary); margin-bottom: 15px;">Escolha a Data</h4>
                        
                        <div class="week-navigation">
                            <button class="week-nav-btn" onclick="changeWeek(-1)">
                                <i class="fas fa-chevron-left"></i>
                                Semana Anterior
                            </button>
                            <div class="week-display" id="weekDisplay">
                                Semana Atual
                            </div>
                            <button class="week-nav-btn" onclick="changeWeek(1)">
                                Próxima Semana
                                <i class="fas fa-chevron-right"></i>
                            </button>
                        </div>

                        <div class="month-year" id="monthYearDisplay">
                            <!-- Mês e ano serão preenchidos via JavaScript -->
                        </div>

                        <div class="days-grid" id="daysGrid">
                            <!-- Dias da semana serão gerados via JavaScript -->
                        </div>
                    </div>

                    <!-- Seção de horários (mantida, mas agora depende da data selecionada) -->
                    <div class="time-selection">
                        <h4 style="color: var(--secondary); margin-bottom: 15px;">Escolha o Horário</h4>
                        <div class="time-slots" id="timeSlots">
                            <!-- Horários carregados via JavaScript baseados na data selecionada -->
                        </div>
                    </div>

                    <button class="btn-primary" onclick="confirmBooking()" id="confirmBtn" disabled>
                        <i class="fas fa-calendar-check"></i>
                        Confirmar Agendamento
                    </button>

                    <button class="btn-secondary" onclick="switchTab('servicos')">
                        <i class="fas fa-arrow-left"></i>
                        Voltar aos Serviços
                    </button>
                </div>
            </div>
        </div>

        <!-- Confirmation Section -->
        <div class="content-section" id="confirmacao">
            <div class="section-hero confirmation-section" id="confirmationSection">
                <div class="section-content">
                    <div class="confirmation-icon">
                        <i class="fas fa-check"></i>
                    </div>
                    
                    <div class="barber-info">
                        <div class="barber-name">Bruno Ferreira</div>
                        <div class="barber-specialty">Agradece sua preferência</div>
                    </div>

                    <h2 class="section-title">Agendamento Confirmado!</h2>
                    <p style="color: var(--text-secondary); margin-bottom: 25px; text-align: center;">
                        Seu agendamento foi realizado com sucesso. Enviamos uma confirmação para seu celular.
                    </p>

                    <div class="confirmation-details">
                        <div class="detail-item">
                            <span>Serviço:</span>
                            <span id="confirm-service">-</span>
                        </div>
                        <div class="detail-item">
                            <span>Data e Hora:</span>
                            <span id="confirm-datetime">-</span>
                        </div>
                        <div class="detail-item">
                            <span>Valor:</span>
                            <span id="confirm-price">-</span>
                        </div>
                        <div class="detail-item">
                            <span>Cliente:</span>
                            <span id="confirm-client">-</span>
                        </div>
                        <div class="detail-item">
                            <span>Celular:</span>
                            <span id="confirm-phone">-</span>
                        </div>
                        <div class="detail-item">
                            <span>Barbeiro:</span>
                            <span>Bruno Ferreira</span>
                        </div>
                    </div>

                    <button class="btn-primary" onclick="newBooking()">
                        <i class="fas fa-plus"></i>
                        Fazer Novo Agendamento
                    </button>

                    <button class="btn-secondary" onclick="shareBooking()">
                        <i class="fas fa-share-alt"></i>
                        Compartilhar
                    </button>
                </div>
            </div>
        </div>

        <!-- Admin Login Section -->
        <div class="content-section" id="admin-login">
            <div class="section-hero admin-login-section">
                <div class="section-content">
                    <div class="barber-info">
                        <div class="barber-name">Acesso Restrito</div>
                        <div class="barber-specialty">Área Exclusiva do Proprietário</div>
                    </div>

                    <h2 class="section-title">Login Administrativo</h2>
                    <div class="admin-login-form">
                        <div class="form-group">
                            <label class="form-label">Usuário</label>
                            <div class="admin-input-container">
                                <div class="admin-input-icon">
                                    <i class="fas fa-user"></i>
                                </div>
                                <input type="text" class="admin-input" placeholder="Digite seu usuário" id="adminUsername">
                            </div>
                        </div>
                        
                        <div class="form-group">
                            <label class="form-label">Senha</label>
                            <div class="admin-input-container">
                                <div class="admin-input-icon">
                                    <i class="fas fa-lock"></i>
                                </div>
                                <input type="password" class="admin-input" placeholder="Digite sua senha" id="adminPassword">
                            </div>
                        </div>

                        <div class="terms-text">
                            Esta área é restrita ao proprietário do estabelecimento
                        </div>

                        <button class="btn-primary" onclick="adminLogin()">
                            <i class="fas fa-sign-in-alt"></i>
                            Acessar Dashboard
                        </button>

                        <button class="btn-secondary" onclick="switchTab('login')">
                            <i class="fas fa-arrow-left"></i>
                            Voltar ao Agendamento
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Admin Section -->
        <div class="content-section" id="admin">
            <div class="section-hero admin-section">
                <div class="section-content">
                    <div class="barber-info">
                        <div class="barber-name">Área Administrativa</div>
                        <div class="barber-specialty">Gestão Completa do Estabelecimento</div>
                    </div>

                    <h2 class="section-title">Dashboard Administrativo</h2>

                    <!-- Ações Administrativas -->
                    <div class="admin-actions">
                        <button class="admin-btn" onclick="generateReport()">
                            <i class="fas fa-file-export"></i>
                            Exportar Relatório
                        </button>
                        <button class="admin-btn" onclick="viewAnalytics()">
                            <i class="fas fa-chart-pie"></i>
                            Ver Analytics
                        </button>
                        <button class="admin-btn images-btn" onclick="switchToImagesSection()">
                            <i class="fas fa-images"></i>
                            Gerenciar Imagens
                        </button>
                        <button class="admin-btn schedule-btn" onclick="switchToScheduleSection()">
                            <i class="fas fa-clock"></i>
                            Gerenciar Horários
                        </button>
                        <button class="admin-btn consultation-btn" onclick="switchTab('consultar')">
                            <i class="fas fa-search"></i>
                            Consultar Cliente
                        </button>
                    </div>

                    <!-- Estatísticas -->
                    <div class="admin-stats">
                        <div class="stat-card">
                            <div class="stat-value" id="total-revenue">R$ 0</div>
                            <div class="stat-label">Faturamento Total</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-value" id="total-bookings">0</div>
                            <div class="stat-label">Agendamentos</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-value" id="avg-ticket">R$ 0</div>
                            <div class="stat-label">Ticket Médio</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-value" id="completion-rate">0%</div>
                            <div class="stat-label">Taxa de Conclusão</div>
                        </div>
                    </div>

                    <!-- Gráfico de Faturamento -->
                    <div class="chart-container">
                        <h4 style="color: var(--secondary); margin-bottom: 15px; text-align: center;">
                            Faturamento Mensal (Últimos 6 Meses)
                        </h4>
                        <div class="chart" id="revenue-chart">
                            <!-- Gráfico gerado via JavaScript -->
                        </div>
                    </div>

                    <!-- Configurações de Notificação -->
                    <div class="admin-settings">
                        <h4 style="color: var(--secondary); margin-bottom: 15px; text-align: center;">
                            🔔 Configurações de Notificação
                        </h4>
                        
                        <div class="settings-group">
                            <label class="settings-label">
                                <i class="fas fa-phone"></i>
                                WhatsApp do Administrador
                            </label>
                            <input type="tel" class="settings-input" id="adminWhatsApp" 
                                   placeholder="5511999999999 (apenas números)" 
                                   value="5511999999999">
                            <div class="settings-help">
                                Número do WhatsApp que receberá as notificações (apenas números, com DDD)
                            </div>
                        </div>

                        <div class="settings-group">
                            <label class="settings-label">
                                <i class="fas fa-bell"></i>
                                Mensagem de Notificação
                            </label>
                            <textarea class="settings-input settings-textarea" id="notificationMessage" rows="3">📋 *NOVO AGENDAMENTO CONFIRMADO*

👤 Cliente: {cliente}
📞 Telefone: {telefone}
✂️ Serviço: {servico}
💰 Valor: R$ {valor}
📅 Data: {data}
⏰ Horário: {hora}

💈 Barbearia Bruno Ferreira</textarea>
                            <div class="settings-help">
                                Use {cliente}, {telefone}, {servico}, {valor}, {data}, {hora} como variáveis
                            </div>
                        </div>

                        <button class="test-notification-btn" onclick="testNotification()">
                            <i class="fas fa-paper-plane"></i>
                            Testar Notificação
                        </button>
                    </div>

                    <!-- Programa de Fidelidade -->
                    <div class="loyalty-section">
                        <h4 style="color: var(--info); margin-bottom: 15px; text-align: center;">
                            💝 Programa de Fidelidade
                        </h4>
                        
                        <div class="loyalty-stats">
                            <div class="loyalty-stat">
                                <div class="loyalty-value" id="total-clients">0</div>
                                <div class="loyalty-label">Clientes Cadastrados</div>
                            </div>
                            <div class="loyalty-stat">
                                <div class="loyalty-value" id="last-message">-</div>
                                <div class="loyalty-label">Última Mensagem</div>
                            </div>
                        </div>

                        <div class="settings-group">
                            <label class="settings-label">
                                <i class="fas fa-heart"></i>
                                Mensagem de Fidelidade
                            </label>
                            <textarea class="settings-input settings-textarea" id="loyaltyMessage" rows="3">💈 *Barbearia Bruno Ferreira*

Olá! 😊

Agradecemos imensamente pela sua confiança e fidelidade! 🙏

Você é muito especial para nós e estamos sempre buscando oferecer o melhor atendimento.

Estamos aqui para cuidar do seu estilo sempre que precisar! ✂️

*Promoção especial para clientes fiéis:*
🎁 10% de desconto no seu próximo agendamento!

Agradecemos pela preferência! ❤️</textarea>
                            <div class="settings-help">
                                Mensagem que será enviada semanalmente para todos os clientes
                            </div>
                        </div>

                        <div class="settings-group">
                            <label class="settings-label">
                                <i class="fas fa-calendar-week"></i>
                                Frequência de Mensagens
                            </label>
                            <select class="settings-input" id="messageFrequency">
                                <option value="7">Semanal (7 dias)</option>
                                <option value="14">Quinzenal (14 dias)</option>
                                <option value="30">Mensal (30 dias)</option>
                            </select>
                            <div class="settings-help">
                                Com que frequência enviar mensagens de fidelidade
                            </div>
                        </div>

                        <button class="send-all-btn" onclick="sendLoyaltyMessages()">
                            <i class="fas fa-paper-plane"></i>
                            Enviar Mensagem para Todos os Clientes
                        </button>

                        <div class="client-list" id="clientList">
                            <!-- Lista de clientes carregada via JavaScript -->
                        </div>
                    </div>

                    <!-- Gestão de Serviços -->
                    <div class="service-management">
                        <h4 style="color: var(--secondary); margin-bottom: 15px; text-align: center;">
                            Gestão de Serviços
                        </h4>
                        <div class="service-form">
                            <input type="text" id="serviceName" class="admin-input" placeholder="Nome do serviço">
                            <div class="form-row">
                                <input type="number" id="servicePrice" class="admin-input" placeholder="Preço (R$)">
                                <input type="number" id="serviceDuration" class="admin-input" placeholder="Duração (min)">
                            </div>
                            <button class="btn-primary" onclick="addService()">
                                <i class="fas fa-plus"></i>
                                Adicionar Serviço
                            </button>
                        </div>
                        <div id="services-management-list">
                            <!-- Serviços carregados via JavaScript -->
                        </div>
                    </div>

                    <!-- Agendamentos Recentes -->
                    <div class="recent-bookings">
                        <h4 style="color: var(--secondary); margin-bottom: 15px; text-align: center;">
                            Agendamentos Recentes
                        </h4>
                        <div id="recent-bookings-list">
                            <!-- Lista carregada via JavaScript -->
                        </div>
                    </div>

                    <!-- Botão Sair -->
                    <button class="admin-btn logout-btn" onclick="adminLogout()" style="width: 100%; margin-top: 20px;">
                        <i class="fas fa-sign-out-alt"></i>
                        Sair
                    </button>

                    <button class="btn-secondary" onclick="switchTab('login')">
                        <i class="fas fa-arrow-left"></i>
                        Voltar ao Agendamento
                    </button>
                </div>
            </div>
        </div>

        <!-- Admin Images Section -->
        <div class="content-section" id="admin-images">
            <div class="section-hero admin-images-section">
                <div class="section-content">
                    <div class="barber-info">
                        <div class="barber-name">Gerenciamento de Imagens</div>
                        <div class="barber-specialty">Personalize as imagens do seu sistema</div>
                    </div>

                    <h2 class="section-title">Gerenciar Imagens de Fundo</h2>

                    <!-- Gerenciamento de Imagens -->
                    <div class="image-management">
                        <h4 style="color: var(--secondary); margin-bottom: 20px; text-align: center;">
                            🖼️ Gerenciamento de Imagens de Fundo
                        </h4>

                        <!-- Header Image -->
                        <div class="image-section">
                            <div class="image-section-title">
                                <i class="fas fa-image"></i>
                                Imagem do Header
                            </div>
                            <div class="image-description">
                                Imagem principal que aparece no topo do site
                            </div>
                            <div class="image-preview" id="headerPreview"></div>
                            
                            <input type="text" class="image-url-input" id="headerImageUrl" 
                                   placeholder="Cole a URL da imagem ou faça upload">
                            
                            <div class="file-input-wrapper">
                                <div class="upload-area" onclick="document.getElementById('headerFileInput').click()">
                                    <i class="fas fa-cloud-upload-alt"></i>
                                    <div class="upload-text">Clique para fazer upload</div>
                                </div>
                                <input type="file" id="headerFileInput" accept="image/*" 
                                       onchange="handleImageUpload(this, 'header')" style="display: none;">
                            </div>
                            
                            <div class="image-actions">
                                <button class="btn-image btn-upload" onclick="applyHeaderImage()">
                                    <i class="fas fa-check"></i>
                                    Aplicar
                                </button>
                                <button class="btn-image btn-test" onclick="testHeaderImage()">
                                    <i class="fas fa-eye"></i>
                                    Testar
                                </button>
                                <button class="btn-image btn-reset" onclick="resetHeaderImage()">
                                    <i class="fas fa-undo"></i>
                                    Resetar
                                </button>
                            </div>
                            
                            <div class="current-image-info" id="headerCurrentInfo">
                                Imagem atual: Padrão
                            </div>
                        </div>

                        <!-- Phone Login Background -->
                        <div class="image-section">
                            <div class="image-section-title">
                                <i class="fas fa-mobile-alt"></i>
                                Fundo - Agendamento
                            </div>
                            <div class="image-description">
                                Imagem de fundo da seção de agendamento por celular
                            </div>
                            <div class="image-preview" id="phoneLoginPreview"></div>
                            
                            <input type="text" class="image-url-input" id="phoneLoginImageUrl" 
                                   placeholder="Cole a URL da imagem ou faça upload">
                            
                            <div class="file-input-wrapper">
                                <div class="upload-area" onclick="document.getElementById('phoneLoginFileInput').click()">
                                    <i class="fas fa-cloud-upload-alt"></i>
                                    <div class="upload-text">Clique para fazer upload</div>
                                </div>
                                <input type="file" id="phoneLoginFileInput" accept="image/*" 
                                       onchange="handleImageUpload(this, 'phoneLogin')" style="display: none;">
                            </div>
                            
                            <div class="image-actions">
                                <button class="btn-image btn-upload" onclick="applyPhoneLoginImage()">
                                    <i class="fas fa-check"></i>
                                    Aplicar
                                </button>
                                <button class="btn-image btn-test" onclick="testPhoneLoginImage()">
                                    <i class="fas fa-eye"></i>
                                    Testar
                                </button>
                                <button class="btn-image btn-reset" onclick="resetPhoneLoginImage()">
                                    <i class="fas fa-undo"></i>
                                    Resetar
                                </button>
                            </div>
                            
                            <div class="current-image-info" id="phoneLoginCurrentInfo">
                                Imagem atual: Padrão
                            </div>
                        </div>

                        <!-- Services Background -->
                        <div class="image-section">
                            <div class="image-section-title">
                                <i class="fas fa-scissors"></i>
                                Fundo - Serviços
                            </div>
                            <div class="image-description">
                                Imagem de fundo da seção de serviços
                            </div>
                            <div class="image-preview" id="servicesPreview"></div>
                            
                            <input type="text" class="image-url-input" id="servicesImageUrl" 
                                   placeholder="Cole a URL da imagem ou faça upload">
                            
                            <div class="file-input-wrapper">
                                <div class="upload-area" onclick="document.getElementById('servicesFileInput').click()">
                                    <i class="fas fa-cloud-upload-alt"></i>
                                    <div class="upload-text">Clique para fazer upload</div>
                                </div>
                                <input type="file" id="servicesFileInput" accept="image/*" 
                                       onchange="handleImageUpload(this, 'services')" style="display: none;">
                            </div>
                            
                            <div class="image-actions">
                                <button class="btn-image btn-upload" onclick="applyServicesImage()">
                                    <i class="fas fa-check"></i>
                                    Aplicar
                                </button>
                                <button class="btn-image btn-test" onclick="testServicesImage()">
                                    <i class="fas fa-eye"></i>
                                    Testar
                                </button>
                                <button class="btn-image btn-reset" onclick="resetServicesImage()">
                                    <i class="fas fa-undo"></i>
                                    Resetar
                                </button>
                            </div>
                            
                            <div class="current-image-info" id="servicesCurrentInfo">
                                Imagem atual: Padrão
                            </div>
                        </div>

                        <!-- Booking Background -->
                        <div class="image-section">
                            <div class="image-section-title">
                                <i class="fas fa-calendar-alt"></i>
                                Fundo - Agendamento
                            </div>
                            <div class="image-description">
                                Imagem de fundo da seção de finalização de agendamento
                            </div>
                            <div class="image-preview" id="bookingPreview"></div>
                            
                            <input type="text" class="image-url-input" id="bookingImageUrl" 
                                   placeholder="Cole a URL da imagem ou faça upload">
                            
                            <div class="file-input-wrapper">
                                <div class="upload-area" onclick="document.getElementById('bookingFileInput').click()">
                                    <i class="fas fa-cloud-upload-alt"></i>
                                    <div class="upload-text">Clique para fazer upload</div>
                                </div>
                                <input type="file" id="bookingFileInput" accept="image/*" 
                                       onchange="handleImageUpload(this, 'booking')" style="display: none;">
                            </div>
                            
                            <div class="image-actions">
                                <button class="btn-image btn-upload" onclick="applyBookingImage()">
                                    <i class="fas fa-check"></i>
                                    Aplicar
                                </button>
                                <button class="btn-image btn-test" onclick="testBookingImage()">
                                    <i class="fas fa-eye"></i>
                                    Testar
                                </button>
                                <button class="btn-image btn-reset" onclick="resetBookingImage()">
                                    <i class="fas fa-undo"></i>
                                    Resetar
                                </button>
                            </div>
                            
                            <div class="current-image-info" id="bookingCurrentInfo">
                                Imagem atual: Padrão
                            </div>
                        </div>

                        <!-- Confirmation Background -->
                        <div class="image-section">
                            <div class="image-section-title">
                                <i class="fas fa-check-circle"></i>
                                Fundo - Confirmação
                            </div>
                            <div class="image-description">
                                Imagem de fundo da seção de confirmação
                            </div>
                            <div class="image-preview" id="confirmationPreview"></div>
                            
                            <input type="text" class="image-url-input" id="confirmationImageUrl" 
                                   placeholder="Cole a URL da imagem ou faça upload">
                            
                            <div class="file-input-wrapper">
                                <div class="upload-area" onclick="document.getElementById('confirmationFileInput').click()">
                                    <i class="fas fa-cloud-upload-alt"></i>
                                    <div class="upload-text">Clique para fazer upload</div>
                                </div>
                                <input type="file" id="confirmationFileInput" accept="image/*" 
                                       onchange="handleImageUpload(this, 'confirmation')" style="display: none;">
                            </div>
                            
                            <div class="image-actions">
                                <button class="btn-image btn-upload" onclick="applyConfirmationImage()">
                                    <i class="fas fa-check"></i>
                                    Aplicar
                                </button>
                                <button class="btn-image btn-test" onclick="testConfirmationImage()">
                                    <i class="fas fa-eye"></i>
                                    Testar
                                </button>
                                <button class="btn-image btn-reset" onclick="resetConfirmationImage()">
                                    <i class="fas fa-undo"></i>
                                    Resetar
                                </button>
                            </div>
                            
                            <div class="current-image-info" id="confirmationCurrentInfo">
                                Imagem atual: Padrão
                            </div>
                        </div>

                        <!-- Consultation Background -->
                        <div class="image-section">
                            <div class="image-section-title">
                                <i class="fas fa-search"></i>
                                Fundo - Consulta
                            </div>
                            <div class="image-description">
                                Imagem de fundo da seção de consulta de agendamentos
                            </div>
                            <div class="image-preview" id="consultationPreview"></div>
                            
                            <input type="text" class="image-url-input" id="consultationImageUrl" 
                                   placeholder="Cole a URL da imagem ou faça upload">
                            
                            <div class="file-input-wrapper">
                                <div class="upload-area" onclick="document.getElementById('consultationFileInput').click()">
                                    <i class="fas fa-cloud-upload-alt"></i>
                                    <div class="upload-text">Clique para fazer upload</div>
                                </div>
                                <input type="file" id="consultationFileInput" accept="image/*" 
                                       onchange="handleImageUpload(this, 'consultation')" style="display: none;">
                            </div>
                            
                            <div class="image-actions">
                                <button class="btn-image btn-upload" onclick="applyConsultationImage()">
                                    <i class="fas fa-check"></i>
                                    Aplicar
                                </button>
                                <button class="btn-image btn-test" onclick="testConsultationImage()">
                                    <i class="fas fa-eye"></i>
                                    Testar
                                </button>
                                <button class="btn-image btn-reset" onclick="resetConsultationImage()">
                                    <i class="fas fa-undo"></i>
                                    Resetar
                                </button>
                            </div>
                            
                            <div class="current-image-info" id="consultationCurrentInfo">
                                Imagem atual: Padrão
                            </div>
                        </div>

                        <!-- Ações em Lote -->
                        <div class="batch-actions">
                            <button class="btn-batch btn-batch-test" onclick="testAllImages()">
                                <i class="fas fa-play-circle"></i>
                                Testar Todas as Imagens
                            </button>
                            <button class="btn-batch btn-batch-reset" onclick="resetAllImages()">
                                <i class="fas fa-broom"></i>
                                Resetar Tudo
                            </button>
                        </div>
                    </div>

                    <!-- Botões de Navegação -->
                    <button class="btn-secondary" onclick="switchToAdminDashboard()">
                        <i class="fas fa-arrow-left"></i>
                        Voltar ao Dashboard
                    </button>

                    <button class="btn-secondary" onclick="switchTab('login')">
                        <i class="fas fa-home"></i>
                        Voltar ao Agendamento
                    </button>
                </div>
            </div>
        </div>

        <!-- Admin Schedule Section -->
        <div class="content-section" id="admin-schedule">
            <div class="section-hero admin-schedule-section">
                <div class="section-content">
                    <div class="barber-info">
                        <div class="barber-name">Gerenciamento de Horários</div>
                        <div class="barber-specialty">Configure os horários disponíveis para cada dia</div>
                    </div>

                    <h2 class="section-title">Gestão de Horários</h2>

                    <!-- Gerenciamento de Horários -->
                    <div class="schedule-management">
                        <h4 style="color: var(--secondary); margin-bottom: 20px; text-align: center;">
                            ⏰ Configuração de Horários por Dia
                        </h4>

                        <div class="schedule-days-container" id="schedule-management-list">
                            <!-- Horários por dia carregados via JavaScript -->
                        </div>

                        <div class="batch-actions">
                            <button class="btn-batch btn-batch-test" onclick="saveAllSchedules()">
                                <i class="fas fa-save"></i>
                                Salvar Todas as Configurações
                            </button>
                            <button class="btn-batch btn-batch-reset" onclick="resetAllSchedules()">
                                <i class="fas fa-undo"></i>
                                Restaurar Padrões
                            </button>
                        </div>
                    </div>

                    <!-- Botões de Navegação -->
                    <button class="btn-secondary" onclick="switchToAdminDashboard()">
                        <i class="fas fa-arrow-left"></i>
                        Voltar ao Dashboard
                    </button>

                    <button class="btn-secondary" onclick="switchTab('login')">
                        <i class="fas fa-home"></i>
                        Voltar ao Agendamento
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // ========== ESTADO GLOBAL DA APLICAÇÃO ==========
        let appState = {
            userPhone: '',
            userName: '',
            selectedService: null,
            selectedDate: null,
            selectedTime: null,
            isAdminLoggedIn: false,
            services: [
                { id: 1, name: "Corte Geral", price: 40, duration: 45, icon: "fa-cut" },
                { id: 2, name: "Alinhamento de Cabelo", price: 40, duration: 30, icon: "fa-ruler-combined" },
                { id: 3, name: "Combo Premium", price: 60, duration: 90, icon: "fa-crown", featured: true },
                { id: 4, name: "Luzes", price: 110, duration: 120, icon: "fa-sun" },
                { id: 5, name: "Pesinho", price: 15, duration: 15, icon: "fa-eraser" },
                { id: 6, name: "Barba", price: 30, duration: 30, icon: "fa-air-freshener" }
            ],
            bookings: [],
            clients: [],
            schedule: {
                segunda: { 
                    open: true, 
                    start: "09:00", 
                    end: "18:00", 
                    interval: 30,
                    removedSlots: [],
                    addedSlots: []
                },
                terca: { 
                    open: true, 
                    start: "09:00", 
                    end: "18:00", 
                    interval: 30,
                    removedSlots: [],
                    addedSlots: []
                },
                quarta: { 
                    open: true, 
                    start: "09:00", 
                    end: "18:00", 
                    interval: 30,
                    removedSlots: [],
                    addedSlots: []
                },
                quinta: { 
                    open: true, 
                    start: "09:00", 
                    end: "18:00", 
                    interval: 30,
                    removedSlots: [],
                    addedSlots: []
                },
                sexta: { 
                    open: true, 
                    start: "09:00", 
                    end: "19:00", 
                    interval: 30,
                    removedSlots: [],
                    addedSlots: []
                },
                sabado: { 
                    open: true, 
                    start: "08:00", 
                    end: "17:00", 
                    interval: 30,
                    removedSlots: [],
                    addedSlots: []
                },
                domingo: { 
                    open: false, 
                    start: "09:00", 
                    end: "13:00", 
                    interval: 30,
                    removedSlots: [],
                    addedSlots: []
                }
            },
            adminSettings: {
                adminWhatsApp: "5511999999999",
                notificationMessage: `📋 *NOVO AGENDAMENTO CONFIRMADO*

👤 Cliente: {cliente}
📞 Telefone: {telefone}
✂️ Serviço: {servico}
💰 Valor: R$ {valor}
📅 Data: {data}
⏰ Horário: {hora}

💈 Barbearia Bruno Ferreira`,
                loyaltyMessage: `💈 *Barbearia Bruno Ferreira*

Olá! 😊

Agradecemos imensamente pela sua confiança e fidelidade! 🙏

Você é muito especial para nós e estamos sempre buscando oferecer o melhor atendimento.

Estamos aqui para cuidar do seu estilo sempre que precisar! ✂️

*Promoção especial para clientes fiéis:*
🎁 10% de desconto no seu próximo agendamento!

Agradecemos pela preferência! ❤️`,
                messageFrequency: "7",
                lastLoyaltyMessage: null
            },
            adminData: {
                revenueData: [
                    { month: 'Jan', revenue: 1200 },
                    { month: 'Fev', revenue: 1800 },
                    { month: 'Mar', revenue: 2200 },
                    { month: 'Abr', revenue: 1900 },
                    { month: 'Mai', revenue: 2500 },
                    { month: 'Jun', revenue: 2800 }
                ]
            }
        };

        // ========== NOVO SISTEMA DE SELEÇÃO DE DATA ==========
        let currentWeekOffset = 0;

        function initializeDateSelection() {
            renderWeekCalendar();
        }

        function renderWeekCalendar() {
            const today = new Date();
            const startOfWeek = new Date(today);
            
            // Calcular o início da semana baseado no offset
            const daysFromMonday = (startOfWeek.getDay() + 6) % 7;
            startOfWeek.setDate(today.getDate() - daysFromMonday + (currentWeekOffset * 7));
            
            const monthYearDisplay = document.getElementById('monthYearDisplay');
            const daysGrid = document.getElementById('daysGrid');
            const weekDisplay = document.getElementById('weekDisplay');
            
            // Atualizar display do mês/ano
            const monthNames = ['Janeiro', 'Fevereiro', 'Março', 'Abril', 'Maio', 'Junho', 
                               'Julho', 'Agosto', 'Setembro', 'Outubro', 'Novembro', 'Dezembro'];
            const monthYear = `${monthNames[startOfWeek.getMonth()]} ${startOfWeek.getFullYear()}`;
            monthYearDisplay.textContent = monthYear;
            
            // Atualizar display da semana
            if (currentWeekOffset === 0) {
                weekDisplay.textContent = 'Esta Semana';
            } else if (currentWeekOffset === 1) {
                weekDisplay.textContent = 'Próxima Semana';
            } else if (currentWeekOffset === -1) {
                weekDisplay.textContent = 'Semana Passada';
            } else if (currentWeekOffset > 1) {
                weekDisplay.textContent = `Em ${currentWeekOffset} semanas`;
            } else {
                weekDisplay.textContent = `Há ${Math.abs(currentWeekOffset)} semanas`;
            }
            
            // Limpar grid
            daysGrid.innerHTML = '';
            
            // Adicionar cabeçalhos dos dias
            const dayHeaders = ['SEG', 'TER', 'QUA', 'QUI', 'SEX', 'SAB', 'DOM'];
            dayHeaders.forEach(header => {
                const dayHeader = document.createElement('div');
                dayHeader.className = 'day-header';
                dayHeader.textContent = header;
                daysGrid.appendChild(dayHeader);
            });
            
            // Adicionar os dias da semana
            for (let i = 0; i < 7; i++) {
                const currentDate = new Date(startOfWeek);
                currentDate.setDate(startOfWeek.getDate() + i);
                
                const dayCell = document.createElement('div');
                dayCell.className = 'day-cell';
                
                // Verificar se é hoje
                const isToday = currentDate.toDateString() === today.toDateString();
                if (isToday) {
                    dayCell.classList.add('today');
                }
                
                // Verificar se o dia está disponível
                const dayOfWeek = getDayOfWeek(currentDate.toISOString().split('T')[0]);
                const isAvailable = appState.schedule[dayOfWeek]?.open;
                
                if (!isAvailable) {
                    dayCell.classList.add('unavailable');
                }
                
                // Verificar se é a data selecionada
                const isSelected = appState.selectedDate === currentDate.toISOString().split('T')[0];
                if (isSelected) {
                    dayCell.classList.add('selected');
                }
                
                dayCell.innerHTML = `
                    <div class="day-number">${currentDate.getDate()}</div>
                    <div class="day-name">${dayHeaders[i]}</div>
                `;
                
                if (isAvailable) {
                    dayCell.addEventListener('click', function() {
                        selectDate(currentDate);
                    });
                }
                
                daysGrid.appendChild(dayCell);
            }
        }

        function selectDate(date) {
            const dateString = date.toISOString().split('T')[0];
            appState.selectedDate = dateString;
            
            // Atualizar a interface
            renderWeekCalendar();
            updateTimeSlots();
            
            showNotification(`Data selecionada: ${formatDisplayDate(dateString)}`);
        }

        function changeWeek(direction) {
            currentWeekOffset += direction;
            renderWeekCalendar();
        }

        function formatDisplayDate(dateString) {
            const date = new Date(dateString);
            const options = { 
                weekday: 'long', 
                day: 'numeric', 
                month: 'long' 
            };
            return date.toLocaleDateString('pt-BR', options);
        }

        function updateTimeSlots() {
            const timeSlots = document.getElementById('timeSlots');
            
            if (!appState.selectedDate) {
                timeSlots.innerHTML = '<div class="no-slots-message">Selecione uma data para ver os horários disponíveis</div>';
                return;
            }
            
            const dayOfWeek = getDayOfWeek(appState.selectedDate);
            const schedule = appState.schedule[dayOfWeek];
            
            if (!schedule || !schedule.open) {
                timeSlots.innerHTML = '<div class="no-slots-message">Não há horários disponíveis para esta data</div>';
                return;
            }
            
            const slots = getAvailableTimeSlots(dayOfWeek);
            
            // Filtrar horários já agendados para esta data
            const bookedSlots = appState.bookings
                .filter(booking => 
                    booking.date === appState.selectedDate && 
                    booking.status !== 'cancelled'
                )
                .map(booking => booking.time);
            
            timeSlots.innerHTML = '';
            
            if (slots.length === 0) {
                timeSlots.innerHTML = '<div class="no-slots-message">Não há horários disponíveis para esta data</div>';
                return;
            }
            
            slots.forEach(slot => {
                const isBooked = bookedSlots.includes(slot);
                const timeSlot = document.createElement('div');
                timeSlot.className = `time-slot ${isBooked ? 'unavailable' : ''}`;
                timeSlot.textContent = slot;
                
                if (!isBooked) {
                    timeSlot.addEventListener('click', function() {
                        document.querySelectorAll('.time-slot').forEach(s => s.classList.remove('selected'));
                        this.classList.add('selected');
                        appState.selectedTime = slot;
                        document.getElementById('confirmBtn').disabled = false;
                    });
                }
                
                timeSlots.appendChild(timeSlot);
            });
            
            // Resetar seleção de horário
            appState.selectedTime = null;
            document.getElementById('confirmBtn').disabled = true;
        }

        // ========== SISTEMA DE HORÁRIOS AVANÇADO ==========
        function initializeScheduleSystem() {
            loadScheduleSettings();
            renderScheduleManagement();
        }

        function loadScheduleSettings() {
            const savedSchedule = localStorage.getItem('barberShopSchedule');
            if (savedSchedule) {
                try {
                    const parsedSchedule = JSON.parse(savedSchedule);
                    // Garantir que todos os dias tenham as propriedades de slots personalizados
                    Object.keys(appState.schedule).forEach(day => {
                        if (parsedSchedule[day]) {
                            appState.schedule[day] = {
                                ...appState.schedule[day],
                                ...parsedSchedule[day],
                                removedSlots: parsedSchedule[day].removedSlots || [],
                                addedSlots: parsedSchedule[day].addedSlots || []
                            };
                        }
                    });
                } catch (e) {
                    console.error('Erro ao carregar horários:', e);
                }
            }
        }

        function saveScheduleSettings() {
            localStorage.setItem('barberShopSchedule', JSON.stringify(appState.schedule));
        }

        function renderScheduleManagement() {
            const container = document.getElementById('schedule-management-list');
            container.innerHTML = '';

            const days = [
                { key: 'segunda', name: 'Segunda-feira', icon: 'fa-calendar-day' },
                { key: 'terca', name: 'Terça-feira', icon: 'fa-calendar-day' },
                { key: 'quarta', name: 'Quarta-feira', icon: 'fa-calendar-day' },
                { key: 'quinta', name: 'Quinta-feira', icon: 'fa-calendar-day' },
                { key: 'sexta', name: 'Sexta-feira', icon: 'fa-calendar-day' },
                { key: 'sabado', name: 'Sábado', icon: 'fa-calendar-week' },
                { key: 'domingo', name: 'Domingo', icon: 'fa-calendar-week' }
            ];

            days.forEach(day => {
                const schedule = appState.schedule[day.key];
                const dayCard = document.createElement('div');
                dayCard.className = 'schedule-day-card';
                dayCard.innerHTML = `
                    <div class="schedule-day-header">
                        <div class="schedule-day-title">
                            <i class="fas ${day.icon}"></i>
                            ${day.name}
                        </div>
                        <div class="schedule-day-status ${schedule.open ? 'status-open' : 'status-closed'}">
                            ${schedule.open ? 'Aberto' : 'Fechado'}
                        </div>
                    </div>
                    
                    <div class="schedule-time-controls">
                        <div class="time-control-group">
                            <div class="time-control-label">Horário de Abertura</div>
                            <input type="time" class="time-control-input" id="${day.key}-start" 
                                   value="${schedule.start}" ${!schedule.open ? 'disabled' : ''}>
                        </div>
                        <div class="time-control-group">
                            <div class="time-control-label">Horário de Fechamento</div>
                            <input type="time" class="time-control-input" id="${day.key}-end" 
                                   value="${schedule.end}" ${!schedule.open ? 'disabled' : ''}>
                        </div>
                    </div>
                    
                    <div class="schedule-time-controls">
                        <div class="time-control-group">
                            <div class="time-control-label">Intervalo entre Horários</div>
                            <select class="time-control-input" id="${day.key}-interval" ${!schedule.open ? 'disabled' : ''}>
                                <option value="15" ${schedule.interval === 15 ? 'selected' : ''}>15 minutos</option>
                                <option value="30" ${schedule.interval === 30 ? 'selected' : ''}>30 minutos</option>
                                <option value="45" ${schedule.interval === 45 ? 'selected' : ''}>45 minutos</option>
                                <option value="60" ${schedule.interval === 60 ? 'selected' : ''}>60 minutos</option>
                            </select>
                        </div>
                    </div>

                    <div class="custom-time-section">
                        <div class="time-control-label">Adicionar Horário Personalizado</div>
                        <div class="custom-time-controls">
                            <input type="time" class="custom-time-input" id="${day.key}-custom-time" 
                                   ${!schedule.open ? 'disabled' : ''}>
                            <button class="btn-add-custom" onclick="addCustomTime('${day.key}')" 
                                    ${!schedule.open ? 'disabled' : ''}>
                                <i class="fas fa-plus"></i> Adicionar
                            </button>
                        </div>
                    </div>
                    
                    <div class="schedule-preview">
                        <div class="preview-title">Horários Disponíveis:</div>
                        <div class="preview-slots-grid" id="${day.key}-preview">
                            <!-- Preview dos horários gerados -->
                        </div>
                    </div>
                    
                    <div class="schedule-actions">
                        <button class="btn-schedule btn-save-schedule" onclick="saveDaySchedule('${day.key}')">
                            <i class="fas fa-save"></i>
                            Salvar Configurações
                        </button>
                        <button class="btn-schedule btn-toggle-schedule" onclick="toggleDaySchedule('${day.key}')">
                            <i class="fas ${schedule.open ? 'fa-lock' : 'fa-lock-open'}"></i>
                            ${schedule.open ? 'Fechar Dia' : 'Abrir Dia'}
                        </button>
                    </div>
                `;
                container.appendChild(dayCard);
                updateDayPreview(day.key);
            });
        }

        function updateDayPreview(dayKey) {
            const schedule = appState.schedule[dayKey];
            const preview = document.getElementById(`${dayKey}-preview`);
            
            if (!preview) return;
            
            if (!schedule.open) {
                preview.innerHTML = '<div class="preview-slot">Dia Fechado</div>';
                return;
            }

            // Gerar slots baseados no intervalo
            const baseSlots = generateTimeSlots(schedule.start, schedule.end, schedule.interval);
            
            // Remover slots excluídos
            const availableSlots = baseSlots.filter(slot => !schedule.removedSlots.includes(slot));
            
            // Adicionar slots personalizados
            const allSlots = [...availableSlots, ...schedule.addedSlots].sort();
            
            preview.innerHTML = '';
            
            if (allSlots.length === 0) {
                preview.innerHTML = '<div class="preview-slot">Nenhum horário disponível</div>';
                return;
            }
            
            allSlots.forEach(slot => {
                const isAdded = schedule.addedSlots.includes(slot);
                const isRemoved = schedule.removedSlots.includes(slot);
                const isBase = baseSlots.includes(slot) && !isRemoved;
                
                const slotElement = document.createElement('div');
                slotElement.className = `preview-slot ${isAdded ? 'added' : ''} ${isRemoved ? 'removed' : ''}`;
                
                let actionsHTML = '';
                if (isBase && !isRemoved) {
                    actionsHTML = `
                        <div class="slot-actions">
                            <button class="btn-slot btn-remove-slot" onclick="removeTimeSlot('${dayKey}', '${slot}')">
                                <i class="fas fa-times"></i>
                            </button>
                        </div>
                    `;
                } else if (isAdded) {
                    actionsHTML = `
                        <div class="slot-actions">
                            <button class="btn-slot btn-remove-slot" onclick="removeAddedTimeSlot('${dayKey}', '${slot}')">
                                <i class="fas fa-times"></i>
                            </button>
                        </div>
                    `;
                } else if (isRemoved) {
                    actionsHTML = `
                        <div class="slot-actions">
                            <button class="btn-slot btn-add-slot" onclick="restoreTimeSlot('${dayKey}', '${slot}')">
                                <i class="fas fa-plus"></i>
                            </button>
                        </div>
                    `;
                }
                
                slotElement.innerHTML = `
                    ${slot}
                    ${actionsHTML}
                `;
                preview.appendChild(slotElement);
            });
        }

        function addCustomTime(dayKey) {
            const customTimeInput = document.getElementById(`${dayKey}-custom-time`);
            const customTime = customTimeInput.value;
            
            if (!customTime) {
                showNotification('Por favor, selecione um horário', 'error');
                return;
            }

            const schedule = appState.schedule[dayKey];
            
            // Verificar se o horário já existe
            const baseSlots = generateTimeSlots(schedule.start, schedule.end, schedule.interval);
            if (schedule.addedSlots.includes(customTime) || 
                (baseSlots.includes(customTime) && !schedule.removedSlots.includes(customTime))) {
                showNotification('Este horário já está disponível', 'warning');
                return;
            }

            // Adicionar ao array de slots personalizados
            schedule.addedSlots.push(customTime);
            schedule.addedSlots.sort();
            
            // Limpar o input
            customTimeInput.value = '';
            
            // Atualizar o preview
            updateDayPreview(dayKey);
            saveScheduleSettings();
            showNotification(`Horário ${customTime} adicionado com sucesso!`);
        }

        function removeTimeSlot(dayKey, timeSlot) {
            const schedule = appState.schedule[dayKey];
            
            if (!schedule.removedSlots.includes(timeSlot)) {
                schedule.removedSlots.push(timeSlot);
                schedule.removedSlots.sort();
                updateDayPreview(dayKey);
                saveScheduleSettings();
                showNotification(`Horário ${timeSlot} removido com sucesso!`);
            }
        }

        function removeAddedTimeSlot(dayKey, timeSlot) {
            const schedule = appState.schedule[dayKey];
            
            schedule.addedSlots = schedule.addedSlots.filter(slot => slot !== timeSlot);
            updateDayPreview(dayKey);
            saveScheduleSettings();
            showNotification(`Horário personalizado ${timeSlot} removido com sucesso!`);
        }

        function restoreTimeSlot(dayKey, timeSlot) {
            const schedule = appState.schedule[dayKey];
            
            schedule.removedSlots = schedule.removedSlots.filter(slot => slot !== timeSlot);
            updateDayPreview(dayKey);
            saveScheduleSettings();
            showNotification(`Horário ${timeSlot} restaurado com sucesso!`);
        }

        function getAvailableTimeSlots(dayKey) {
            const schedule = appState.schedule[dayKey];
            
            if (!schedule.open) {
                return [];
            }

            // Gerar slots baseados no intervalo
            const baseSlots = generateTimeSlots(schedule.start, schedule.end, schedule.interval);
            
            // Remover slots excluídos
            const availableSlots = baseSlots.filter(slot => !schedule.removedSlots.includes(slot));
            
            // Adicionar slots personalizados
            const allSlots = [...availableSlots, ...schedule.addedSlots].sort();
            
            return allSlots;
        }

        function saveDaySchedule(dayKey) {
            const startInput = document.getElementById(`${dayKey}-start`);
            const endInput = document.getElementById(`${dayKey}-end`);
            const intervalInput = document.getElementById(`${dayKey}-interval`);
            
            if (!startInput || !endInput || !intervalInput) {
                showNotification('Elementos não encontrados', 'error');
                return;
            }

            const start = startInput.value;
            const end = endInput.value;
            const interval = parseInt(intervalInput.value);

            if (!start || !end) {
                showNotification('Por favor, preencha todos os horários', 'error');
                return;
            }

            if (start >= end) {
                showNotification('O horário de abertura deve ser anterior ao de fechamento', 'error');
                return;
            }

            appState.schedule[dayKey].start = start;
            appState.schedule[dayKey].end = end;
            appState.schedule[dayKey].interval = interval;

            saveScheduleSettings();
            updateDayPreview(dayKey);
            showNotification(`Horários da ${getDayName(dayKey)} salvos com sucesso!`);
        }

        function toggleDaySchedule(dayKey) {
            appState.schedule[dayKey].open = !appState.schedule[dayKey].open;
            
            // Habilitar/desabilitar inputs
            const startInput = document.getElementById(`${dayKey}-start`);
            const endInput = document.getElementById(`${dayKey}-end`);
            const intervalInput = document.getElementById(`${dayKey}-interval`);
            const customTimeInput = document.getElementById(`${dayKey}-custom-time`);
            const addCustomButton = document.querySelector(`.btn-add-custom[onclick="addCustomTime('${dayKey}')"]`);
            
            if (startInput) startInput.disabled = !appState.schedule[dayKey].open;
            if (endInput) endInput.disabled = !appState.schedule[dayKey].open;
            if (intervalInput) intervalInput.disabled = !appState.schedule[dayKey].open;
            if (customTimeInput) customTimeInput.disabled = !appState.schedule[dayKey].open;
            if (addCustomButton) addCustomButton.disabled = !appState.schedule[dayKey].open;
            
            // Atualizar preview
            updateDayPreview(dayKey);
            
            // Atualizar status
            const statusElement = document.querySelector(`#${dayKey}-preview`).closest('.schedule-day-card').querySelector('.schedule-day-status');
            if (statusElement) {
                statusElement.textContent = appState.schedule[dayKey].open ? 'Aberto' : 'Fechado';
                statusElement.className = `schedule-day-status ${appState.schedule[dayKey].open ? 'status-open' : 'status-closed'}`;
            }
            
            // Atualizar botão
            const button = document.querySelector(`.btn-toggle-schedule[onclick="toggleDaySchedule('${dayKey}')"]`);
            if (button) {
                button.innerHTML = `<i class="fas ${appState.schedule[dayKey].open ? 'fa-lock' : 'fa-lock-open'}"></i>
                                   ${appState.schedule[dayKey].open ? 'Fechar Dia' : 'Abrir Dia'}`;
            }

            saveScheduleSettings();
            showNotification(`${getDayName(dayKey)} ${appState.schedule[dayKey].open ? 'aberto' : 'fechado'} com sucesso!`);
        }

        function saveAllSchedules() {
            const days = ['segunda', 'terca', 'quarta', 'quinta', 'sexta', 'sabado', 'domingo'];
            let hasError = false;

            days.forEach(dayKey => {
                if (appState.schedule[dayKey].open) {
                    const startInput = document.getElementById(`${dayKey}-start`);
                    const endInput = document.getElementById(`${dayKey}-end`);
                    const intervalInput = document.getElementById(`${dayKey}-interval`);

                    if (!startInput || !endInput || !intervalInput) {
                        hasError = true;
                        return;
                    }

                    const start = startInput.value;
                    const end = endInput.value;

                    if (!start || !end) {
                        hasError = true;
                        showNotification(`Preencha os horários da ${getDayName(dayKey)}`, 'error');
                        return;
                    }

                    if (start >= end) {
                        hasError = true;
                        showNotification(`Horários inválidos na ${getDayName(dayKey)}`, 'error');
                        return;
                    }

                    appState.schedule[dayKey].start = start;
                    appState.schedule[dayKey].end = end;
                    appState.schedule[dayKey].interval = parseInt(intervalInput.value);
                }
            });

            if (!hasError) {
                saveScheduleSettings();
                showNotification('Todos os horários foram salvos com sucesso!');
            }
        }

        function resetAllSchedules() {
            if (confirm('Tem certeza que deseja restaurar todos os horários para os padrões? Isso removerá todos os horários personalizados.')) {
                appState.schedule = {
                    segunda: { 
                        open: true, 
                        start: "09:00", 
                        end: "18:00", 
                        interval: 30,
                        removedSlots: [],
                        addedSlots: []
                    },
                    terca: { 
                        open: true, 
                        start: "09:00", 
                        end: "18:00", 
                        interval: 30,
                        removedSlots: [],
                        addedSlots: []
                    },
                    quarta: { 
                        open: true, 
                        start: "09:00", 
                        end: "18:00", 
                        interval: 30,
                        removedSlots: [],
                        addedSlots: []
                    },
                    quinta: { 
                        open: true, 
                        start: "09:00", 
                        end: "18:00", 
                        interval: 30,
                        removedSlots: [],
                        addedSlots: []
                    },
                    sexta: { 
                        open: true, 
                        start: "09:00", 
                        end: "19:00", 
                        interval: 30,
                        removedSlots: [],
                        addedSlots: []
                    },
                    sabado: { 
                        open: true, 
                        start: "08:00", 
                        end: "17:00", 
                        interval: 30,
                        removedSlots: [],
                        addedSlots: []
                    },
                    domingo: { 
                        open: false, 
                        start: "09:00", 
                        end: "13:00", 
                        interval: 30,
                        removedSlots: [],
                        addedSlots: []
                    }
                };
                
                saveScheduleSettings();
                renderScheduleManagement();
                showNotification('Todos os horários foram restaurados para os padrões!');
            }
        }

        function getDayName(dayKey) {
            const names = {
                segunda: 'Segunda-feira',
                terca: 'Terça-feira',
                quarta: 'Quarta-feira',
                quinta: 'Quinta-feira',
                sexta: 'Sexta-feira',
                sabado: 'Sábado',
                domingo: 'Domingo'
            };
            return names[dayKey] || dayKey;
        }

        function getDayOfWeek(dateString) {
            const date = new Date(dateString);
            const days = ['domingo', 'segunda', 'terca', 'quarta', 'quinta', 'sexta', 'sabado'];
            return days[date.getDay()];
        }

        function generateTimeSlots(start, end, interval) {
            const slots = [];
            const [startHour, startMinute] = start.split(':').map(Number);
            const [endHour, endMinute] = end.split(':').map(Number);
            
            let currentHour = startHour;
            let currentMinute = startMinute;
            
            while (currentHour < endHour || (currentHour === endHour && currentMinute < endMinute)) {
                const timeString = `${currentHour.toString().padStart(2, '0')}:${currentMinute.toString().padStart(2, '0')}`;
                slots.push(timeString);
                
                currentMinute += interval;
                if (currentMinute >= 60) {
                    currentHour += Math.floor(currentMinute / 60);
                    currentMinute = currentMinute % 60;
                }
            }
            
            return slots;
        }

        // ========== SISTEMA DE IMAGENS ==========
        const DEFAULT_IMAGES = {
            header: 'https://images.unsplash.com/photo-1585747860715-2ba37e788b70?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2074&q=80',
            phoneLogin: 'https://images.unsplash.com/photo-1562157873-818bc0726f68?ixlib=rb-4.0.3&auto=format&fit=crop&w=2074&q=80',
            services: 'https://images.unsplash.com/photo-1599351431208-50ef6f1e5e2a?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80',
            booking: 'https://images.unsplash.com/photo-1511735111819-9a3f7709049c?ixlib=rb-4.0.3&auto=format&fit=crop&w=1974&q=80',
            confirmation: 'https://images.unsplash.com/photo-1544140708-514b7837e6b5?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80',
            consultation: 'https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80'
        };

        let currentImages = { ...DEFAULT_IMAGES };

        // Inicializar sistema de imagens
        function initializeImageSystem() {
            loadImageSettings();
            updateAllPreviews();
            updateAllCurrentInfo();
            applyAllImages();
        }

        // Carregar configurações salvas
        function loadImageSettings() {
            const savedImages = localStorage.getItem('barberShopImages');
            if (savedImages) {
                try {
                    const parsedImages = JSON.parse(savedImages);
                    currentImages = { ...DEFAULT_IMAGES, ...parsedImages };
                } catch (e) {
                    console.error('Erro ao carregar imagens:', e);
                    currentImages = { ...DEFAULT_IMAGES };
                }
            }
        }

        // Salvar configurações
        function saveImageSettings() {
            localStorage.setItem('barberShopImages', JSON.stringify(currentImages));
        }

        // Aplicar todas as imagens
        function applyAllImages() {
            applyHeaderImage(false);
            applyPhoneLoginImage(false);
            applyServicesImage(false);
            applyBookingImage(false);
            applyConfirmationImage(false);
            applyConsultationImage(false);
        }

        // Atualizar todos os previews
        function updateAllPreviews() {
            updatePreview('header');
            updatePreview('phoneLogin');
            updatePreview('services');
            updatePreview('booking');
            updatePreview('confirmation');
            updatePreview('consultation');
        }

        // Atualizar informações atuais
        function updateAllCurrentInfo() {
            updateCurrentInfo('header');
            updateCurrentInfo('phoneLogin');
            updateCurrentInfo('services');
            updateCurrentInfo('booking');
            updateCurrentInfo('confirmation');
            updateCurrentInfo('consultation');
        }

        // Atualizar preview individual
        function updatePreview(section) {
            const preview = document.getElementById(`${section}Preview`);
            if (preview && currentImages[section]) {
                preview.style.backgroundImage = `url('${currentImages[section]}')`;
            }
        }

        // Atualizar informação atual
        function updateCurrentInfo(section) {
            const info = document.getElementById(`${section}CurrentInfo`);
            if (info) {
                const isDefault = currentImages[section] === DEFAULT_IMAGES[section];
                info.textContent = isDefault ? 
                    'Imagem atual: Padrão' : 
                    'Imagem atual: Personalizada';
            }
        }

        // Manipular upload de arquivo
        function handleImageUpload(input, section) {
            const file = input.files[0];
            if (file) {
                if (!file.type.startsWith('image/')) {
                    showNotification('Por favor, selecione apenas arquivos de imagem!', 'error');
                    return;
                }

                if (file.size > 5 * 1024 * 1024) {
                    showNotification('A imagem deve ter no máximo 5MB!', 'error');
                    return;
                }

                const reader = new FileReader();
                reader.onload = function(e) {
                    const imageUrl = e.target.result;
                    document.getElementById(`${section}ImageUrl`).value = imageUrl;
                    document.getElementById(`${section}Preview`).style.backgroundImage = `url('${imageUrl}')`;
                    showNotification('Imagem carregada com sucesso! Clique em "Aplicar" para salvar.', 'info');
                };
                reader.onerror = function() {
                    showNotification('Erro ao carregar a imagem!', 'error');
                };
                reader.readAsDataURL(file);
            }
        }

        // ========== FUNÇÕES PARA IMAGENS ==========
        function applyHeaderImage(showNotification = true) {
            let url = document.getElementById('headerImageUrl').value || currentImages.header;
            if (url) {
                currentImages.header = url;
                document.getElementById('headerSection').style.backgroundImage = 
                    `linear-gradient(rgba(10, 15, 28, 0.9), rgba(10, 15, 28, 0.7)), url('${url}')`;
                updatePreview('header');
                updateCurrentInfo('header');
                saveImageSettings();
                if (showNotification) showNotification('Imagem do header aplicada com sucesso!');
            }
        }

        function testHeaderImage() {
            const url = document.getElementById('headerImageUrl').value || currentImages.header;
            if (url) {
                document.getElementById('headerPreview').style.backgroundImage = `url('${url}')`;
                showNotification('Preview do header atualizado!', 'info');
            }
        }

        function resetHeaderImage() {
            if (confirm('Resetar imagem do header para o padrão?')) {
                currentImages.header = DEFAULT_IMAGES.header;
                document.getElementById('headerImageUrl').value = '';
                document.getElementById('headerFileInput').value = '';
                applyHeaderImage();
                showNotification('Imagem do header resetada para o padrão!');
            }
        }

        function applyPhoneLoginImage(showNotification = true) {
            let url = document.getElementById('phoneLoginImageUrl').value || currentImages.phoneLogin;
            if (url) {
                currentImages.phoneLogin = url;
                document.getElementById('phoneLoginSection').style.backgroundImage = 
                    `linear-gradient(rgba(10, 15, 28, 0.95), rgba(10, 15, 28, 0.9)), url('${url}')`;
                updatePreview('phoneLogin');
                updateCurrentInfo('phoneLogin');
                saveImageSettings();
                if (showNotification) showNotification('Imagem do agendamento aplicada com sucesso!');
            }
        }

        function testPhoneLoginImage() {
            const url = document.getElementById('phoneLoginImageUrl').value || currentImages.phoneLogin;
            if (url) {
                document.getElementById('phoneLoginPreview').style.backgroundImage = `url('${url}')`;
                showNotification('Preview do agendamento atualizado!', 'info');
            }
        }

        function resetPhoneLoginImage() {
            if (confirm('Resetar imagem do agendamento para o padrão?')) {
                currentImages.phoneLogin = DEFAULT_IMAGES.phoneLogin;
                document.getElementById('phoneLoginImageUrl').value = '';
                document.getElementById('phoneLoginFileInput').value = '';
                applyPhoneLoginImage();
                showNotification('Imagem do agendamento resetada para o padrão!');
            }
        }

        function applyServicesImage(showNotification = true) {
            let url = document.getElementById('servicesImageUrl').value || currentImages.services;
            if (url) {
                currentImages.services = url;
                document.getElementById('servicesSection').style.backgroundImage = 
                    `linear-gradient(rgba(10, 15, 28, 0.95), rgba(10, 15, 28, 0.9)), url('${url}')`;
                updatePreview('services');
                updateCurrentInfo('services');
                saveImageSettings();
                if (showNotification) showNotification('Imagem dos serviços aplicada com sucesso!');
            }
        }

        function testServicesImage() {
            const url = document.getElementById('servicesImageUrl').value || currentImages.services;
            if (url) {
                document.getElementById('servicesPreview').style.backgroundImage = `url('${url}')`;
                showNotification('Preview dos serviços atualizado!', 'info');
            }
        }

        function resetServicesImage() {
            if (confirm('Resetar imagem dos serviços para o padrão?')) {
                currentImages.services = DEFAULT_IMAGES.services;
                document.getElementById('servicesImageUrl').value = '';
                document.getElementById('servicesFileInput').value = '';
                applyServicesImage();
                showNotification('Imagem dos serviços resetada para o padrão!');
            }
        }

        function applyBookingImage(showNotification = true) {
            let url = document.getElementById('bookingImageUrl').value || currentImages.booking;
            if (url) {
                currentImages.booking = url;
                document.getElementById('bookingSection').style.backgroundImage = 
                    `linear-gradient(rgba(10, 15, 28, 0.95), rgba(10, 15, 28, 0.9)), url('${url}')`;
                updatePreview('booking');
                updateCurrentInfo('booking');
                saveImageSettings();
                if (showNotification) showNotification('Imagem do agendamento aplicada com sucesso!');
            }
        }

        function testBookingImage() {
            const url = document.getElementById('bookingImageUrl').value || currentImages.booking;
            if (url) {
                document.getElementById('bookingPreview').style.backgroundImage = `url('${url}')`;
                showNotification('Preview do agendamento atualizado!', 'info');
            }
        }

        function resetBookingImage() {
            if (confirm('Resetar imagem do agendamento para o padrão?')) {
                currentImages.booking = DEFAULT_IMAGES.booking;
                document.getElementById('bookingImageUrl').value = '';
                document.getElementById('bookingFileInput').value = '';
                applyBookingImage();
                showNotification('Imagem do agendamento resetada para o padrão!');
            }
        }

        function applyConfirmationImage(showNotification = true) {
            let url = document.getElementById('confirmationImageUrl').value || currentImages.confirmation;
            if (url) {
                currentImages.confirmation = url;
                document.getElementById('confirmationSection').style.backgroundImage = 
                    `linear-gradient(rgba(10, 15, 28, 0.95), rgba(10, 15, 28, 0.9)), url('${url}')`;
                updatePreview('confirmation');
                updateCurrentInfo('confirmation');
                saveImageSettings();
                if (showNotification) showNotification('Imagem da confirmação aplicada com sucesso!');
            }
        }

        function testConfirmationImage() {
            const url = document.getElementById('confirmationImageUrl').value || currentImages.confirmation;
            if (url) {
                document.getElementById('confirmationPreview').style.backgroundImage = `url('${url}')`;
                showNotification('Preview da confirmação atualizado!', 'info');
            }
        }

        function resetConfirmationImage() {
            if (confirm('Resetar imagem da confirmação para o padrão?')) {
                currentImages.confirmation = DEFAULT_IMAGES.confirmation;
                document.getElementById('confirmationImageUrl').value = '';
                document.getElementById('confirmationFileInput').value = '';
                applyConfirmationImage();
                showNotification('Imagem da confirmação resetada para o padrão!');
            }
        }

        function applyConsultationImage(showNotification = true) {
            let url = document.getElementById('consultationImageUrl').value || currentImages.consultation;
            if (url) {
                currentImages.consultation = url;
                document.getElementById('consultationSection').style.backgroundImage = 
                    `linear-gradient(rgba(10, 15, 28, 0.95), rgba(10, 15, 28, 0.9)), url('${url}')`;
                updatePreview('consultation');
                updateCurrentInfo('consultation');
                saveImageSettings();
                if (showNotification) showNotification('Imagem da consulta aplicada com sucesso!');
            }
        }

        function testConsultationImage() {
            const url = document.getElementById('consultationImageUrl').value || currentImages.consultation;
            if (url) {
                document.getElementById('consultationPreview').style.backgroundImage = `url('${url}')`;
                showNotification('Preview da consulta atualizado!', 'info');
            }
        }

        function resetConsultationImage() {
            if (confirm('Resetar imagem da consulta para o padrão?')) {
                currentImages.consultation = DEFAULT_IMAGES.consultation;
                document.getElementById('consultationImageUrl').value = '';
                document.getElementById('consultationFileInput').value = '';
                applyConsultationImage();
                showNotification('Imagem da consulta resetada para o padrão!');
            }
        }

        function testAllImages() {
            testHeaderImage();
            setTimeout(() => testPhoneLoginImage(), 300);
            setTimeout(() => testServicesImage(), 600);
            setTimeout(() => testBookingImage(), 900);
            setTimeout(() => testConfirmationImage(), 1200);
            setTimeout(() => testConsultationImage(), 1500);
            setTimeout(() => showNotification('Todos os previews foram atualizados!', 'info'), 1800);
        }

        function resetAllImages() {
            if (confirm('Tem certeza que deseja resetar TODAS as imagens para os padrões originais?')) {
                currentImages = { ...DEFAULT_IMAGES };
                document.querySelectorAll('.image-url-input').forEach(input => input.value = '');
                document.querySelectorAll('input[type="file"]').forEach(input => input.value = '');
                applyAllImages();
                updateAllPreviews();
                updateAllCurrentInfo();
                saveImageSettings();
                showNotification('Todas as imagens foram resetadas para os padrões originais!');
            }
        }

        // ========== FUNÇÕES DE NAVEGAÇÃO ADMIN ==========
        function switchToImagesSection() {
            switchTab('admin-images');
        }

        function switchToScheduleSection() {
            switchTab('admin-schedule');
        }

        function switchToAdminDashboard() {
            switchTab('admin');
        }

        // ========== CREDENCIAIS DO ADMIN ==========
        const ADMIN_CREDENTIALS = {
            username: "admin",
            password: "bruno123"
        };

        // ========== FUNÇÕES PRINCIPAIS ==========
        function initializeApp() {
            loadFromLocalStorage();
            renderServices();
            initializeImageSystem();
            initializeScheduleSystem();
            updateAdminDashboard();
            loadAdminSettings();
            checkLoyaltyMessages();
        }

        function switchTab(tabName) {
            document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
            document.querySelectorAll('.content-section').forEach(s => s.classList.remove('active'));
            
            const targetTab = document.querySelector(`[data-tab="${tabName}"]`);
            if (targetTab) targetTab.classList.add('active');
            
            document.getElementById(tabName).classList.add('active');

            if (tabName === 'admin' && !appState.isAdminLoggedIn) {
                showAdminLogin();
            }
        }

        function showNotification(message, type = 'success') {
            const notification = document.createElement('div');
            notification.className = `notification ${type}`;
            notification.textContent = message;
            document.body.appendChild(notification);
            
            setTimeout(() => notification.remove(), 3000);
        }

        // ========== SISTEMA DE AGENDAMENTO ==========
        function verifyPhone() {
            const phone = document.getElementById('phoneNumber').value;
            const name = document.getElementById('userName').value;
            
            if (!phone || phone.replace(/\D/g, '').length < 11) {
                showNotification('Por favor, insira um número de celular válido', 'error');
                return;
            }

            if (!name) {
                showNotification('Por favor, insira seu nome', 'error');
                return;
            }

            appState.userPhone = phone;
            appState.userName = name;

            showNotification('Código de verificação enviado para seu celular');
            setTimeout(() => switchTab('servicos'), 2000);
        }

        function renderServices() {
            const serviceList = document.getElementById('serviceList');
            serviceList.innerHTML = '';

            appState.services.forEach(service => {
                const serviceItem = document.createElement('div');
                serviceItem.className = `service-item ${service.featured ? 'featured' : ''}`;
                serviceItem.innerHTML = `
                    ${service.featured ? '<div class="featured-badge">Popular</div>' : ''}
                    <div class="service-header">
                        <div class="service-icon">
                            <i class="fas ${service.icon}"></i>
                        </div>
                        <div class="service-info">
                            <h3>${service.name}</h3>
                            <div class="service-description">
                                <i class="fas fa-clock"></i>
                                <span>${service.duration} min</span>
                            </div>
                        </div>
                    </div>
                    <div class="service-price">
                        R$ ${service.price}
                    </div>
                `;
                serviceItem.addEventListener('click', function() {
                    document.querySelectorAll('.service-item').forEach(i => i.classList.remove('selected'));
                    this.classList.add('selected');
                    appState.selectedService = {
                        name: service.name,
                        price: service.price,
                        duration: service.duration
                    };
                    document.getElementById('continueBtn').disabled = false;
                });
                serviceList.appendChild(serviceItem);
            });
        }

        function proceedToBooking() {
            if (!appState.selectedService) {
                showNotification('Por favor, selecione um serviço', 'error');
                return;
            }

            document.getElementById('summary-service').textContent = appState.selectedService.name;
            document.getElementById('summary-duration').textContent = `${appState.selectedService.duration} min`;
            document.getElementById('summary-price').textContent = `R$ ${appState.selectedService.price}`;
            document.getElementById('summary-total').textContent = `R$ ${appState.selectedService.price}`;

            // Inicializar a seleção de data
            initializeDateSelection();
            switchTab('agendar');
        }

        function confirmBooking() {
            if (!appState.selectedDate) {
                showNotification('Por favor, selecione uma data', 'error');
                return;
            }

            if (!appState.selectedTime) {
                showNotification('Por favor, selecione um horário', 'error');
                return;
            }

            const newBooking = {
                id: Date.now(),
                client: appState.userName,
                phone: appState.userPhone,
                service: appState.selectedService.name,
                amount: appState.selectedService.price,
                date: appState.selectedDate,
                time: appState.selectedTime,
                status: 'confirmed',
                timestamp: new Date().toISOString()
            };

            appState.bookings.unshift(newBooking);
            addClient(appState.userPhone, appState.userName);
            saveToLocalStorage();
            sendAdminNotification(newBooking);

            document.getElementById('confirm-service').textContent = appState.selectedService.name;
            document.getElementById('confirm-datetime').textContent = `${formatDisplayDate(appState.selectedDate)} às ${appState.selectedTime}`;
            document.getElementById('confirm-price').textContent = `R$ ${appState.selectedService.price}`;
            document.getElementById('confirm-client').textContent = appState.userName;
            document.getElementById('confirm-phone').textContent = appState.userPhone;

            showNotification('Agendamento confirmado com sucesso!');
            switchTab('confirmacao');
        }

        function newBooking() {
            appState.selectedService = null;
            appState.selectedDate = null;
            appState.selectedTime = null;
            currentWeekOffset = 0;
            
            document.querySelectorAll('.service-item').forEach(i => i.classList.remove('selected'));
            document.querySelectorAll('.time-slot').forEach(s => s.classList.remove('selected'));
            document.getElementById('continueBtn').disabled = true;
            document.getElementById('confirmBtn').disabled = true;
            document.getElementById('phoneNumber').value = '';
            document.getElementById('userName').value = '';
            switchTab('login');
        }

        function shareBooking() {
            const shareText = `Agendei um horário na Barbearia Bruno Ferreira!\nServiço: ${appState.selectedService.name}\nData: ${formatDisplayDate(appState.selectedDate)} às ${appState.selectedTime}`;
            
            if (navigator.share) {
                navigator.share({
                    title: 'Barbearia Bruno Ferreira',
                    text: shareText,
                    url: window.location.href
                });
            } else {
                navigator.clipboard.writeText(shareText);
                showNotification('Texto copiado para a área de transferência!');
            }
        }

        // ========== SISTEMA ADMINISTRATIVO ==========
        function showAdminLogin() {
            switchTab('admin-login');
        }

        function adminLogin() {
            const username = document.getElementById('adminUsername').value;
            const password = document.getElementById('adminPassword').value;

            if (!username || !password) {
                showNotification('Por favor, preencha todos os campos', 'error');
                return;
            }

            if (username === ADMIN_CREDENTIALS.username && password === ADMIN_CREDENTIALS.password) {
                appState.isAdminLoggedIn = true;
                showNotification('Login realizado com sucesso!');
                
                addAdminTab();
                updateAdminDashboard();
                loadAdminSettings();
                
                setTimeout(() => switchTab('admin'), 1000);
            } else {
                showNotification('Credenciais inválidas!', 'error');
            }
        }

        function adminLogout() {
            appState.isAdminLoggedIn = false;
            showNotification('Logout realizado com sucesso');
            removeAdminTab();
            switchTab('login');
            document.getElementById('adminUsername').value = '';
            document.getElementById('adminPassword').value = '';
        }

        function addAdminTab() {
            if (document.querySelector('[data-tab="admin"]')) return;

            const navTabs = document.querySelector('.nav-tabs');
            const adminTab = document.createElement('button');
            adminTab.className = 'nav-tab';
            adminTab.setAttribute('data-tab', 'admin');
            adminTab.innerHTML = `<i class="fas fa-chart-line"></i>Admin`;
            adminTab.addEventListener('click', function() {
                if (appState.isAdminLoggedIn) {
                    switchTab('admin');
                } else {
                    showAdminLogin();
                }
            });
            navTabs.appendChild(adminTab);
        }

        function removeAdminTab() {
            const adminTab = document.querySelector('[data-tab="admin"]');
            if (adminTab) adminTab.remove();
        }

        function updateAdminDashboard() {
            if (!appState.isAdminLoggedIn) return;

            const completedBookings = appState.bookings.filter(b => b.status === 'completed');
            const totalRevenue = completedBookings.reduce((sum, booking) => sum + booking.amount, 0);
            const totalBookings = appState.bookings.length;
            const avgTicket = completedBookings.length > 0 ? totalRevenue / completedBookings.length : 0;
            const completionRate = totalBookings > 0 ? (completedBookings.length / totalBookings) * 100 : 0;

            document.getElementById('total-revenue').textContent = `R$ ${totalRevenue}`;
            document.getElementById('total-bookings').textContent = totalBookings;
            document.getElementById('avg-ticket').textContent = `R$ ${avgTicket.toFixed(2)}`;
            document.getElementById('completion-rate').textContent = `${completionRate.toFixed(1)}%`;

            updateRevenueChart();
            updateRecentBookings();
            renderServicesManagement();
            updateLoyaltyStats();
        }

        function updateRevenueChart() {
            const chartContainer = document.getElementById('revenue-chart');
            chartContainer.innerHTML = '';

            const maxRevenue = Math.max(...appState.adminData.revenueData.map(d => d.revenue));

            appState.adminData.revenueData.forEach(data => {
                const barHeight = (data.revenue / maxRevenue) * 100;
                const bar = document.createElement('div');
                bar.className = 'chart-bar';
                bar.style.height = `${barHeight}%`;
                bar.innerHTML = `
                    <div class="chart-value">R$ ${data.revenue}</div>
                    <div class="chart-label">${data.month}</div>
                `;
                chartContainer.appendChild(bar);
            });
        }

        function updateRecentBookings() {
            const container = document.getElementById('recent-bookings-list');
            container.innerHTML = '';

            const recentBookings = appState.bookings.slice(0, 10);
            
            if (recentBookings.length === 0) {
                container.innerHTML = '<p style="text-align: center; color: var(--text-secondary);">Nenhum agendamento encontrado</p>';
                return;
            }

            recentBookings.forEach(booking => {
                const bookingItem = document.createElement('div');
                bookingItem.className = 'booking-item';
                bookingItem.innerHTML = `
                    <div class="booking-info">
                        <h4>${booking.client}</h4>
                        <div class="booking-meta">
                            ${booking.service} • ${booking.date} ${booking.time}
                        </div>
                    </div>
                    <div style="text-align: right;">
                        <div class="booking-amount">R$ ${booking.amount}</div>
                        <div class="status-badge status-${booking.status}">
                            ${booking.status === 'confirmed' ? 'Confirmado' : 
                              booking.status === 'completed' ? 'Concluído' : 'Cancelado'}
                        </div>
                    </div>
                `;
                container.appendChild(bookingItem);
            });
        }

        // ========== SISTEMA DE FIDELIDADE ==========
        function addClient(phone, name) {
            const existingClient = appState.clients.find(client => client.phone === phone);
            
            if (!existingClient) {
                const newClient = {
                    id: Date.now(),
                    phone: phone,
                    name: name,
                    registrationDate: new Date().toISOString(),
                    lastMessageDate: null,
                    totalBookings: 1
                };
                appState.clients.push(newClient);
            } else {
                existingClient.totalBookings += 1;
                existingClient.name = name;
            }
            
            saveToLocalStorage();
            updateLoyaltyStats();
        }

        function sendLoyaltyMessage(client) {
            let message = appState.adminSettings.loyaltyMessage;
            message = message.replace(/{cliente}/g, client.name);
            const encodedMessage = encodeURIComponent(message);
            const whatsappUrl = `https://wa.me/${client.phone}?text=${encodedMessage}`;
            window.open(whatsappUrl, '_blank');
            client.lastMessageDate = new Date().toISOString();
            appState.adminSettings.lastLoyaltyMessage = new Date().toISOString();
            saveToLocalStorage();
            updateLoyaltyStats();
        }

        function sendLoyaltyMessages() {
            if (!appState.isAdminLoggedIn) {
                showNotification('Acesso negado!', 'error');
                return;
            }

            if (appState.clients.length === 0) {
                showNotification('Nenhum cliente cadastrado para enviar mensagens.', 'warning');
                return;
            }

            appState.clients.forEach((client, index) => {
                setTimeout(() => {
                    sendLoyaltyMessage(client);
                }, index * 2000);
            });

            showNotification(`Mensagens de fidelidade sendo enviadas para ${appState.clients.length} clientes!`, 'info');
        }

        function checkLoyaltyMessages() {
            const frequency = parseInt(appState.adminSettings.messageFrequency);
            const lastMessage = appState.adminSettings.lastLoyaltyMessage;
            
            if (!lastMessage) return;
            
            const lastMessageDate = new Date(lastMessage);
            const today = new Date();
            const diffTime = Math.abs(today - lastMessageDate);
            const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
            
            if (diffDays >= frequency) {
                if (confirm(`Já se passaram ${diffDays} dias desde a última mensagem de fidelidade. Deseja enviar para todos os clientes agora?`)) {
                    sendLoyaltyMessages();
                }
            }
        }

        function updateLoyaltyStats() {
            document.getElementById('total-clients').textContent = appState.clients.length;
            
            const lastMessage = appState.adminSettings.lastLoyaltyMessage;
            if (lastMessage) {
                const date = new Date(lastMessage).toLocaleDateString('pt-BR');
                document.getElementById('last-message').textContent = date;
            } else {
                document.getElementById('last-message').textContent = 'Nunca';
            }
            
            renderClientList();
        }

        function renderClientList() {
            const container = document.getElementById('clientList');
            container.innerHTML = '';

            if (appState.clients.length === 0) {
                container.innerHTML = '<p style="text-align: center; color: var(--text-secondary); padding: 20px;">Nenhum cliente cadastrado</p>';
                return;
            }

            appState.clients.forEach(client => {
                const clientItem = document.createElement('div');
                clientItem.className = 'client-item';
                clientItem.innerHTML = `
                    <div class="client-info">
                        <h4>${client.name}</h4>
                        <div class="client-meta">
                            ${client.phone} • ${client.totalBookings} agendamento(s)
                        </div>
                    </div>
                    <div class="client-actions">
                        <button class="btn-small btn-message" onclick="sendLoyaltyMessage(${JSON.stringify(client).replace(/"/g, '&quot;')})">
                            <i class="fas fa-paper-plane"></i>
                        </button>
                        <button class="btn-small btn-remove" onclick="removeClient(${client.id})">
                            <i class="fas fa-trash"></i>
                        </button>
                    </div>
                `;
                container.appendChild(clientItem);
            });
        }

        function removeClient(clientId) {
            if (confirm('Tem certeza que deseja remover este cliente da lista?')) {
                appState.clients = appState.clients.filter(client => client.id !== clientId);
                saveToLocalStorage();
                updateLoyaltyStats();
                showNotification('Cliente removido com sucesso!');
            }
        }

        // ========== SISTEMA DE NOTIFICAÇÃO WHATSAPP ==========
        function sendAdminNotification(booking) {
            const adminWhatsApp = appState.adminSettings.adminWhatsApp;
            let message = appState.adminSettings.notificationMessage;
            
            message = message
                .replace(/{cliente}/g, booking.client)
                .replace(/{telefone}/g, booking.phone)
                .replace(/{servico}/g, booking.service)
                .replace(/{valor}/g, booking.amount)
                .replace(/{data}/g, booking.date)
                .replace(/{hora}/g, booking.time);

            const encodedMessage = encodeURIComponent(message);
            const whatsappUrl = `https://wa.me/${adminWhatsApp}?text=${encodedMessage}`;
            window.open(whatsappUrl, '_blank');
        }

        function testNotification() {
            if (!appState.isAdminLoggedIn) {
                showNotification('Acesso negado!', 'error');
                return;
            }

            const testBooking = {
                client: "Cliente Teste",
                phone: "(11) 99999-9999",
                service: "Corte Geral",
                amount: 40,
                date: new Date().toLocaleDateString('pt-BR'),
                time: "14:00"
            };

            sendAdminNotification(testBooking);
            showNotification('Notificação de teste enviada! Verifique o WhatsApp.');
        }

        function loadAdminSettings() {
            const savedSettings = localStorage.getItem('barberShopAdminSettings');
            if (savedSettings) {
                appState.adminSettings = { ...appState.adminSettings, ...JSON.parse(savedSettings) };
            }
            
            document.getElementById('adminWhatsApp').value = appState.adminSettings.adminWhatsApp;
            document.getElementById('notificationMessage').value = appState.adminSettings.notificationMessage;
            document.getElementById('loyaltyMessage').value = appState.adminSettings.loyaltyMessage;
            document.getElementById('messageFrequency').value = appState.adminSettings.messageFrequency;
        }

        function saveAdminSettings() {
            appState.adminSettings.adminWhatsApp = document.getElementById('adminWhatsApp').value;
            appState.adminSettings.notificationMessage = document.getElementById('notificationMessage').value;
            appState.adminSettings.loyaltyMessage = document.getElementById('loyaltyMessage').value;
            appState.adminSettings.messageFrequency = document.getElementById('messageFrequency').value;
            
            localStorage.setItem('barberShopAdminSettings', JSON.stringify(appState.adminSettings));
            showNotification('Configurações salvas com sucesso!');
        }

        // ========== GESTÃO DE SERVIÇOS ==========
        function renderServicesManagement() {
            const container = document.getElementById('services-management-list');
            container.innerHTML = '';

            appState.services.forEach(service => {
                const serviceElement = document.createElement('div');
                serviceElement.className = 'booking-item';
                serviceElement.innerHTML = `
                    <div class="booking-info">
                        <h4>${service.name}</h4>
                        <div class="booking-meta">
                            ${service.duration} min • R$ ${service.price}
                        </div>
                    </div>
                    <div class="service-actions">
                        <button class="btn-small btn-edit" onclick="editService(${service.id})">
                            <i class="fas fa-edit"></i>
                        </button>
                        <button class="btn-small btn-delete" onclick="deleteService(${service.id})">
                            <i class="fas fa-trash"></i>
                        </button>
                    </div>
                `;
                container.appendChild(serviceElement);
            });
        }

        function addService() {
            const name = document.getElementById('serviceName').value;
            const price = parseFloat(document.getElementById('servicePrice').value);
            const duration = parseInt(document.getElementById('serviceDuration').value);

            if (!name || !price || !duration) {
                showNotification('Por favor, preencha todos os campos', 'error');
                return;
            }

            const newService = {
                id: Date.now(),
                name: name,
                price: price,
                duration: duration,
                icon: 'fa-scissors'
            };

            appState.services.push(newService);
            saveToLocalStorage();
            renderServices();
            renderServicesManagement();
            
            document.getElementById('serviceName').value = '';
            document.getElementById('servicePrice').value = '';
            document.getElementById('serviceDuration').value = '';
            
            showNotification('Serviço adicionado com sucesso!');
        }

        function editService(serviceId) {
            const service = appState.services.find(s => s.id === serviceId);
            if (service) {
                document.getElementById('serviceName').value = service.name;
                document.getElementById('servicePrice').value = service.price;
                document.getElementById('serviceDuration').value = service.duration;
                
                appState.services = appState.services.filter(s => s.id !== serviceId);
                saveToLocalStorage();
                renderServices();
                renderServicesManagement();
                showNotification('Serviço pronto para edição', 'warning');
            }
        }

        function deleteService(serviceId) {
            if (confirm('Tem certeza que deseja excluir este serviço?')) {
                appState.services = appState.services.filter(s => s.id !== serviceId);
                saveToLocalStorage();
                renderServices();
                renderServicesManagement();
                showNotification('Serviço excluído com sucesso!');
            }
        }

        // ========== OUTRAS FUNÇÕES ADMIN ==========
        function generateReport() {
            if (!appState.isAdminLoggedIn) {
                showNotification('Acesso negado!', 'error');
                return;
            }

            const reportData = {
                totalRevenue: appState.bookings.filter(b => b.status === 'completed').reduce((sum, b) => sum + b.amount, 0),
                totalBookings: appState.bookings.length,
                completedBookings: appState.bookings.filter(b => b.status === 'completed').length,
                totalClients: appState.clients.length,
                services: appState.services.length,
                date: new Date().toLocaleDateString('pt-BR')
            };

            const reportText = `RELATÓRIO BARBEARIA BRUNO FERREIRA
Data: ${reportData.date}
Faturamento Total: R$ ${reportData.totalRevenue}
Total de Agendamentos: ${reportData.totalBookings}
Agendamentos Concluídos: ${reportData.completedBookings}
Clientes Cadastrados: ${reportData.totalClients}
Serviços Cadastrados: ${reportData.services}`;

            navigator.clipboard.writeText(reportText);
            showNotification('Relatório copiado para a área de transferência!');
        }

        function viewAnalytics() {
            if (!appState.isAdminLoggedIn) {
                showNotification('Acesso negado!', 'error');
                return;
            }
            showNotification('Analytics carregados com sucesso!');
        }

        function clearAllData() {
            if (!appState.isAdminLoggedIn) {
                showNotification('Acesso negado!', 'error');
                return;
            }

            if (confirm('ATENÇÃO: Isso irá apagar TODOS os dados. Tem certeza?')) {
                localStorage.clear();
                appState.bookings = [];
                appState.clients = [];
                appState.services = [
                    { id: 1, name: "Corte Geral", price: 40, duration: 45, icon: "fa-cut" },
                    { id: 2, name: "Alinhamento de Cabelo", price: 40, duration: 30, icon: "fa-ruler-combined" },
                    { id: 3, name: "Combo Premium", price: 60, duration: 90, icon: "fa-crown", featured: true },
                    { id: 4, name: "Luzes", price: 110, duration: 120, icon: "fa-sun" },
                    { id: 5, name: "Pesinho", price: 15, duration: 15, icon: "fa-eraser" },
                    { id: 6, name: "Barba", price: 30, duration: 30, icon: "fa-air-freshener" }
                ];
                
                saveToLocalStorage();
                renderServices();
                updateAdminDashboard();
                showNotification('Todos os dados foram resetados!');
            }
        }

        // ========== UTILITÁRIOS ==========
        function saveToLocalStorage() {
            localStorage.setItem('barberShopData', JSON.stringify({
                services: appState.services,
                bookings: appState.bookings,
                clients: appState.clients
            }));
        }

        function loadFromLocalStorage() {
            const saved = localStorage.getItem('barberShopData');
            if (saved) {
                const data = JSON.parse(saved);
                appState.services = data.services || appState.services;
                appState.bookings = data.bookings || [];
                appState.clients = data.clients || [];
            }
        }

        // Máscara para telefone
        document.getElementById('phoneNumber').addEventListener('input', function(e) {
            let value = e.target.value.replace(/\D/g, '');
            if (value.length > 11) value = value.substring(0, 11);
            
            if (value.length > 0) {
                value = value.replace(/^(\d{2})(\d)/g, '($1) $2');
                if (value.length > 10) {
                    value = value.replace(/(\d{5})(\d)/, '$1-$2');
                } else {
                    value = value.replace(/(\d{4})(\d)/, '$1-$2');
                }
            }
            
            e.target.value = value;
        });

        // Máscara para telefone na consulta
        document.getElementById('consultPhoneNumber').addEventListener('input', function(e) {
            let value = e.target.value.replace(/\D/g, '');
            if (value.length > 11) value = value.substring(0, 11);
            
            if (value.length > 0) {
                value = value.replace(/^(\d{2})(\d)/g, '($1) $2');
                if (value.length > 10) {
                    value = value.replace(/(\d{5})(\d)/, '$1-$2');
                } else {
                    value = value.replace(/(\d{4})(\d)/, '$1-$2');
                }
            }
            
            e.target.value = value;
        });

        // Event Listeners para navegação
        document.querySelectorAll('.nav-tab').forEach(tab => {
            tab.addEventListener('click', function() {
                const tabName = this.getAttribute('data-tab');
                if (tabName === 'admin' && !appState.isAdminLoggedIn) {
                    showAdminLogin();
                    return;
                }
                switchTab(tabName);
            });
        });

        // Event Listeners para salvar configurações
        document.getElementById('adminWhatsApp')?.addEventListener('blur', saveAdminSettings);
        document.getElementById('notificationMessage')?.addEventListener('blur', saveAdminSettings);
        document.getElementById('loyaltyMessage')?.addEventListener('blur', saveAdminSettings);
        document.getElementById('messageFrequency')?.addEventListener('change', saveAdminSettings);

        // Inicializar aplicação
        document.addEventListener('DOMContentLoaded', initializeApp);
    </script>
</body>
</html># agendamento
