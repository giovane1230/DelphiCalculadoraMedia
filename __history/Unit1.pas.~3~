unit Unit1;

interface

uses
  Winapi.Windows, Winapi.Messages, System.SysUtils, System.Variants, System.Classes, Vcl.Graphics,
  Vcl.Controls, Vcl.Forms, Vcl.Dialogs, Vcl.StdCtrls, Vcl.NumberBox;

type
  TedtNota1 = class(TForm)
    Label1: TLabel;
    Label2: TLabel;
    Label3: TLabel;
    Label4: TLabel;
    btnCalcular: TButton;
    edtNota1: TEdit;
    edtNota2: TEdit;
    edtNota3: TEdit;
    lblMedia: TLabel;
    lblSituacao: TLabel;
    procedure btnCalcularClick(Sender: TObject);
  private
    { Private declarations }
  public
    { Public declarations }
  end;

var
  edtNota1: TedtNota1;

implementation

{$R *.dfm}

procedure TedtNota1.btnCalcularClick(Sender: TObject);
var
n1, n2, n3, media: Double;
valido: Boolean;
begin
valido := True;

if not TryStrToFloat(edtNota1.Text, n1) or (n1 < 0) or (n1 > 10) then
begin
  ShowMessage('Digite uma nota valida, entre 0 e 10 no campo 1.');
  valido := False;
  edtNota1.SetFocus;
  Exit;
end;
if not TryStrToFloat(edtNota2.Text, n2) or (n2 < 0) or (n2 > 10) then
  begin
    ShowMessage('Digite uma nota válida entre 0 e 10 no campo 2.');
    valido := False;
    edtNota2.SetFocus;
    Exit;
  end;

  if not TryStrToFloat(edtNota3.Text, n3) or (n3 < 0) or (n3 > 10) then
  begin
    ShowMessage('Digite uma nota válida entre 0 e 10 no campo 3.');
    valido := False;
    edtNota3.SetFocus;
    Exit;
  end;

  if valido then
  begin
    media := (n1 + n2 + n3) / 3;

    lblMedia.Caption := 'Média: ' + FormatFloat('0.00', media);

    if media >= 7 then
      lblSituacao.Caption := 'Situação: Aprovado'
    else if media >= 5 then
      lblSituacao.Caption := 'Situação: Recuperação'
    else
      lblSituacao.Caption := 'Situação: Reprovado';
  end;
end;
end.
